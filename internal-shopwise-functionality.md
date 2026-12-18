---
label: Internal
icon: lock
---

# Shopwise functionality brief

Internal briefing for an AI comparing a new Shopify integration's requirements with Shopwise. Written 18 December 2026 from the Shopwise app source (`rixxo-devops/Shopwise-App`) and the customer docs in this repo. This file is excluded from the docs site.

## How to mark a requirement

Mark every requirement with one of these labels before calling it extra work.

| Label | Meaning |
| :--- | :--- |
| **IN** | Shopwise already does this for every shop that turns the setting on. |
| **CONFIG** | The behaviour exists. A merchant switches it on per shop. No code change. |
| **OW** | OrderWise does it: an eCommerce session setting, or the SQL in an API export definition. Shopwise only stores the export id and reads the columns. |
| **FORK** | The shared app does not do this. A copy of Shopwise would need new code. |
| **UNUSED** | The code is in the Shopwise repository, and it is not on the live Shopwise admin menu. |
| **HARDCODED** | A one-off is already compiled into the shared app. Further one-offs of this kind are why a fork is safer than editing Shopwise. |

A requirement is extra when the label is **FORK**. **CONFIG** and **OW** are setup, not a new app. **HARDCODED** items are already a reason to keep the next client's rules out of Shopwise.

## What Shopwise is

Shopwise is one embedded Shopify app, shared by many shops. It connects each Shopify store to that shop's OrderWise company.

Direction of data:

- Shopify to OrderWise: orders, the customer on the order, payment, delivery method, delivery address, line prices, stock location, promised date.
- OrderWise to Shopify: free stock, product fields, order status (fulfil, cancel, or refund), tracking, customer credit figures.

It is a connector. It does not take payment, calculate shipping rates, run a checkout, or replace OrderWise. Shopify remains the shop. OrderWise remains the ERP.

One OrderWise company can serve several Shopify stores. Each store has its own OrderWise eCommerce session, its own credentials, and its own mappings. Sessions are not shared between shops, because OrderWise order numbers collide when they are.

The live admin menu is Home, Configuration, SMTP Settings, Log Manager, and Billing Manager.

## How it runs

- Remix app, embedded in Shopify admin, Polaris UI.
- One Node process serves every shop. Shop settings sit in one Prisma database (the schema is SQLite), keyed by the `myshopify.com` domain.
- Shopify Admin API, GraphQL and REST. Scopes cover customers, orders, products, inventory, fulfilments, and locations.
- OrderWise REST. The app gets a bearer token with `GET {base URL}token/gettoken` and HTTP Basic auth. The Basic value is the base64 of `username:password`, stored as the credential hash. Orders are `POST {base URL}/sales/order?session_id={session}`. Exports are `POST {base URL}/system/export-definition/{id}` with an empty JSON array.
- A 403 refreshes the OrderWise token and retries. A 400 on order import is treated as a validation error and is not retried, except the duplicate-import case below.
- Order create is a Shopify `orders/create` webhook. Order hold release is an `orders/updated` webhook, registered per shop by a script, not by the app toml. GDPR webhooks (customer data request, customer redact, shop redact) are declared on the app.
- Stock, product, status, credit, token refresh, and missed-order catch-up are separate Node scripts. They are started on a schedule outside the web process. The scripts themselves do not contain a 15-minute timer. The customer docs describe a 15-minute poll, which is the schedule those scripts are run on.
- Feature checks call the app's own permission route and look at the shop's active Shopify subscription. A shop on the whitelist skips that check. The live order, stock, status, credit, and catch-up paths all ask for the feature code `sync_orders`.

Production hosts seen in the app config are `shopwise.rixxo.co.uk` and `shopwise.rixxo.com`. The app proxy prefix is `apps`, subpath `shopwise`.

## What each shop stores

`OrderWiseIntegrationSetting`, one row per shop:

- OrderWise base URL, credential hash, eCommerce session id, bearer token and expiry.
- Default OrderWise customer id.
- Default stock location id.
- Notification email for failed syncs.
- Export definition ids for stock, product, and order status.
- Optional tracking URL and tracking number templates. The live fulfilment path reads `trackNumber` and `trackingLink` from the export row, and the template fields are unused in that path.
- Hashes used to avoid repeating the same log line.

`AdditionalSettings`, one row per shop:

- Turn payment mapping off for every order, or turn shipping mapping off for every order.
- Customer mode: one shared OrderWise customer, or one OrderWise customer per Shopify customer.
- Customer metafield, in `namespace.key` form, type integer.
- Missed-order interval and lookback. The column is named `cronIntervalHours`. The catch-up script compares it as minutes. An empty value falls back to 15 minutes. Lookback defaults to 24 hours and is forced back to 24 if it is missing, below 1, or above 168.
- Excluded order tags, comma-separated.
- Shipment notification on or off (Shopify "notify customer" when a fulfilment is created).
- Multi stock location on or off.
- Order hold on or off, plus the Shopify financial status that releases the hold.
- Order type mapping on or off.
- Promised date: order date, order date plus a number of days, or omit.

Also per shop: payment method rows, shipping method rows, status rows, product field rows, stock location rows, order type rows, a credit-mapping row, and an SMTP row.

Logs are rows with shop, type, status, message, and an optional stack trace. Log Manager is the screen for those rows.

## Order import

**IN / CONFIG.** This is the core of the app.

### When an order is sent

1. Shopify sends `orders/create`.
2. If order hold is on, the create webhook returns without sending the order.
3. If the shop's subscription does not include `sync_orders`, the webhook returns without sending the order.
4. The app builds an OrderWise payload and `POST`s it. Up to three attempts. Back-off between attempts. A 400 stops the retries. A 403 refreshes the token.
5. On success, the Shopify order is tagged `orderWiseID_` plus the `orderId` OrderWise returned.
6. On failure, the Shopify order is tagged `sync_failed`. If one-to-one customer mode is on and the customer metafield definition is missing, the tag is `sync_failed_cause_metafield_missing` instead. The notification email is sent.

Draft orders (`source_name` of `shopify_draft_order`) use a separate payload builder from checkout orders. Both builders send the same kind of order. The catch-up script uses one builder for every order it retries.

There is no "only paid orders" gate in the running code. A commented check for `financial_status === paid` is not active. Unpaid orders import unless order hold is on.

### Order hold

**CONFIG.** When hold is on:

- `orders/create` does nothing.
- `orders/updated` sends the order once `financial_status` equals the status saved on the shop (the merchant picks that status), and only if the order does not already have an `orderWiseID_` tag.
- A five-minute lock stops two update webhooks processing the same order together.
- The catch-up script uses the same financial-status check.

### Catch-up for missed orders

**CONFIG.** The missed-order script lists Shopify orders created inside the lookback window, stopping five minutes before "now" so it does not race the webhook.

It skips an order that has any of these tags:

- any tag the merchant listed
- `sync_failed`
- `sync_failed_cause_metafield_missing`
- any tag starting with `orderWiseID_`

The live `orders/create` webhook does not read the exclusion list. An exclusion tag stops the catch-up. It does not stop the first webhook. A fork that must hold marketplace orders out of OrderWise on the first webhook has to add that check. The customer docs describe exclusion tags as the way to hold orders back, and they also say the lookback is 168 hours: after that, removing a tag does not import the order.

A failed order is tagged `sync_failed`, and the catch-up then skips it. Removing that tag inside the lookback window lets the catch-up try again.

### Duplicate imports

If OrderWise answers 400 with a message that the order has already been imported for the session, Shopwise lists that day's OrderWise orders and, when `eCommerceOrderNumber` matches, treats the import as a success and tags the Shopify order. That recovery looks at the current UTC date only.

### What is on the OrderWise order

Header:

- `eCommerceOrderNumber` and `customerOrderReference`: the Shopify order name, for example `#1001`.
- `systemOrderType`: always `1`.
- `orderType`: only when order-type mapping is on and a tag matches. Otherwise the field is left off.
- `orderGross`: Shopify `total_price`.
- `deliveryGross`: the first shipping line's price, minus shipping discounts on every shipping line. Never below zero.
- `deliveryMethodId`: the mapped OrderWise delivery method, when shipping mapping is on and a shipping code is present.
- `orderDate` and `requiredDate`: the Shopify `created_at`, trimmed to 19 characters. Promised-date settings do not change these two.
- `promisedDate`: see below. Omitted entirely in "don't send" mode.

Customer block: statement name, email, billing address, town, postcode, country, phone. Company goes in address line 3. Invoice name and address are the billing address. Contact name, phone, and email are the Shopify customer.

Delivery address, when shipping mapping is on and a shipping address exists: delivery name, contact name, address, town, country, country code, postcode, phone, email, and the delivery method id. Contact name is the company on the shipping address when one is present, otherwise the person's name.

Lines: see pricing. Each Shopify line is its own OrderWise line, matched by SKU (`variantCode` and `itemNumber` are both the SKU). `calculateLineSystemPrice` is false. Shopwise sends `itemGross` only.

Payments, unless excluded: one payment, method id from the mapping, amount `total_price`, description "Shopify Payment".

A header discount or surcharge when the lines plus delivery do not equal `total_price`. See balance records.

A partial fulfilment adds an attachment whose note asks OrderWise to review the order. The note is capped at 150 characters because OrderWise rejects a longer note.

### What the order payload leaves out

These are **FORK** if a requirement needs them:

- The Shopify order note, note attributes (except `clinic_code`, which is only used for tags), and line-item properties. Properties are absent from the payload, including properties whose names start with `_`. The customer docs describe that absence as "ignored".
- A parent link from a warranty, accessory, or service line back to the appliance. Each add-on is its own SKU.
- Tax codes, and a taxable true/false flag. VAT is inside `itemGross` when Shopify prices already include tax. When they do not, Shopwise adds the line's tax onto the line total before sending a gross price. OrderWise then works out VAT from that gross figure using the session's fallback tax codes. A penny or two of VAT difference is expected. The order total is what must match Shopify.
- Analysis fields, other than the single optional `orderType` id.
- Duties, tips, and gift-card lines as their own rows. Any of those that sit inside `total_price` and outside the product lines and the first shipping charge become the balance discount or surcharge.
- More than the first shipping line's method and price.
- More than the first payment gateway.
- A per-shop tag prefix. `orderWiseID_` is fixed.

## Customers

Two modes. **CONFIG.**

**Single customer.** Every order is sent with the OrderWise customer id typed into basic settings. Typical for B2C.

**One to one.** The app reads an integer customer metafield, for example `custom.customer_account_number`. That value is sent as OrderWise `customer.id`. Saving the setting creates the metafield definition as `number_integer` if it is missing. A text metafield fails the write-back. After a successful import, Shopwise writes the `customerId` OrderWise returned back onto that metafield.

The app does not search OrderWise by email, then by name and address. The customer docs describe that cascade. In the app, a missing metafield value means `customer.id` is sent empty, and OrderWise's own session rules decide whether to attach the order to an existing customer or create one. The session options that support that are "add delivery address to existing customer if not found" and "add customer contact to existing customer if not found". Matching and creation beyond the metafield are **OW**, not Shopwise code.

Customer tags are read for one purpose: a tag `wholesale` makes Shopwise add `clinic_id_{Shopify customer id}` and `clinic` on the Shopify order. A note attribute `clinic_code` adds `clinic_id_{code}` and `patient`. Those tags are not sent to OrderWise.

There is no customer create/update feed of its own, and no Shopify customer webhook that writes into OrderWise outside an order.

## Pricing and balance records

**IN**, with two OrderWise header records that are **OW** setup.

For a line that is still fully unfulfilled, Shopwise takes catalogue price times quantity, subtracts that line's discount allocations, and adds tax only when Shopify prices are not already tax-inclusive. That total is sent as a unit gross. When the total does not divide evenly by the quantity, the line is split: most units at the truncated unit price, one unit carrying the leftover pennies. A £10.00 line for quantity 3 after a 1p discount is 2 at £9.99 and 1 at £10.01.

A line already partly fulfilled keeps the older per-unit calculation. The remaining gap on the order still goes to the balance line.

If the same line is split across stock locations, the pennies sit on a quantity of 1 at one of those locations.

`orderGross` and the payment stay equal to Shopify `total_price`. Delivery is the first shipping price minus shipping discounts.

If lines plus delivery are above `total_price`, Shopwise sends one discount. If they are below, it sends one surcharge. The amount is gross, uncapped. The descriptions must match exactly:

- `Shopwise round discount don't delete` — fixed gross discount, tax code T0
- `Shopwise round surcharge don't delete` — fixed gross surcharge, tax code T0

OrderWise looks those up by description. Renaming them breaks the import. When the figures already match, neither record is sent.

The eCommerce session must keep **Show sales price inc. tax** on, and must keep **Use delivery method system tax code if not provided** and **Use variant system tax code if not provided** ticked. With those off, OrderWise can reject the order with a 400.

## Promised date

**CONFIG.** Set per shop under additional settings. Applies only to orders imported after the save. Three modes:

- **Order date.** Default. The Shopify order's calendar day in UK time (`Europe/London`). An order at 23:50 UK is that day even if the import runs after midnight.
- **Order date plus N days.** N is a whole number from 1 to 365. Counting starts the day after the order date. Saturday and Sunday are skipped when their boxes are ticked, which is the default. Bank holidays count as normal days. An invalid N is rejected in the settings screen. If a bad N is already stored, the import falls back to the order date.
- **Don't send.** `promisedDate` is left off the header and off every line, and the eCommerce session's own rule applies.

The same date is written on the header and on every line.

## Payment and shipping mappings

**CONFIG.**

Each payment row is a Shopify gateway code (the value in `payment_gateway_names`, matched exactly) and an OrderWise payment method id. A row can be marked omit, which drops the payment block for that gateway only. A shop-level switch drops payments on every order. An empty gateway does not fail the import. A non-empty gateway with no mapping fails it, tags `sync_failed`, and emails.

Each shipping row is a Shopify shipping rate code (the first shipping line's `code`, matched exactly) and an OrderWise delivery method id. A shop-level switch drops shipping method and delivery address. With the switch off, a missing shipping code fails the import. That includes a converted draft that has no delivery method. An unmapped code fails the import.

Third-party rate apps (ShipX and similar) only work when the code they write onto the Shopify order is the code stored in the mapping. Shopwise does not speak to the rate app.

## Order type

**CONFIG.** Off by default. When on, Shopwise looks at the order's tags, finds the first active mapping whose tag is on the order (lowest database id wins), and sends that OrderWise order type id as `orderHeader.orderType`. No match means the field is left off. `systemOrderType` stays 1 either way.

This is the only built-in way to vary the OrderWise order header from a Shopify tag.

## Status, fulfilment, tracking, cancel, refund

**CONFIG**, and the rows themselves are **OW** because they come from an export definition.

The status script posts the shop's status export definition, reads the rows, and finds Shopify orders created in the last five days whose tags include `orderWiseID_` plus the export column `orderNumber`. The standard SQL sets `orderNumber` to OrderWise `oh_id`. The tag written at import is `orderWiseID_` plus the id OrderWise returned as `orderId`. Those two have to be the same id or the status update will not find the order.

The merchant maps an OrderWise status string to one of three Shopify actions. The match is exact, including case and spacing. An unmapped status is logged and emailed, and that order is skipped.

- **Fulfilled.** Shopwise loads the order's fulfilment orders and fulfils the whole of the first one. It does not split by line or by quantity. It does not create a second fulfilment for a later parcel. Tracking number and URL come from the export columns `trackNumber` and `trackingLink`. `notify_customer` follows the shop's shipment notification setting. A warranty that sits on its own fulfilment is left open, so the Shopify order can stay partially fulfilled.
- **Cancelled.** `POST` the order cancel endpoint, if the order is not already cancelled.
- **Refunded.** A full refund of every line and of shipping, against the original sale or authorisation, with customer notify off. There is no partial refund.

**HARDCODED.** If the Shopify order has a tag `b&q` (any case), the tracking company is `FedEx`. Every other order gets tracking company `Other`. That rule is compiled into the shared status script.

Orders older than five days are outside this sync even if OrderWise shipped them yesterday. A second parcel, a per-line fulfilment, a carrier chosen from the delivery method, and a partial refund are **FORK**.

## Stock

**CONFIG** plus **OW** SQL.

Off until a stock export definition id is saved. The script posts that definition, expects `sku` and `freeStock` (it will also accept `stockQty`), finds the Shopify variant by exact SKU, and sets Shopify **available** at a location to that free-stock figure. It does this by adjusting available by the difference. It does not subtract stock Shopify has already committed. During a hold, or in the gap before OrderWise has the order, the next stock run can put that unit back on sale. That is the intended result: available equals OrderWise free stock.

With multi stock location off, the update hits the variant's first inventory level, or the shop's first location if it has none.

With multi stock location on, the export must also return `StocklocationId`. Each OrderWise location id is mapped to a Shopify location. The script activates the inventory item at that location if needed, then sets available there. A missing or unmapped location id fails that SKU and is logged.

Duplicate Shopify SKUs are not handled. The lookup is one variant per SKU.

Kit and manufactured stock are **OW**: a different SQL export (the docs include one) that publishes buildable quantity. Shopwise still just writes the `freeStock` number it is given.

Alternate codes are **OW**: include them in the SQL if a Shopify SKU is an OrderWise alternate code. The app matches the string it receives.

Stock never flows Shopify to OrderWise.

## Products

**CONFIG** plus **OW** SQL. Off when the product export definition id is empty.

The export's `sku` column is the match key. The merchant maps other export columns onto Shopify fields. Supported targets include title, description HTML, vendor, product type, tags, status, SEO title and description, media, collections, variant price, compare-at price, barcode, weight, taxable, requires shipping, inventory item cost, and total inventory. A column that is not one of those becomes a product metafield in the namespace `custom`, type single line text.

If the SKU exists, those fields are updated. If it does not, Shopwise creates a product, turns inventory tracking on, sets the variant SKU and price, and can attach media. The create mutation does not force a draft status in code. The customer docs say new products are created disabled. If "do not create products" is required, that is **FORK**: the running path creates when the SKU is missing, and the docs' "this can be suppressed" is not a setting in the data model.

Sale prices: a variant is on sale when compare-at is higher than price. While that is true, an incoming OrderWise price is written to compare-at and the selling price is left alone. Clearing compare-at in Shopify lets the next run write the OrderWise price into the selling price. Shopify rejects a compare-at that is lower than the selling price, so a price drop below the live sale price does not apply until compare-at is cleared.

There is no trade price list, no per-customer price, and no B2B catalogue sync. Mapping one price column to the variant price is the whole price feature. The home screen's "B2B price list syncing" line is marketing copy.

Product data never flows Shopify to OrderWise. Images only move if the export and the field mapping include a media URL the create/update path can use.

## Credit

**CONFIG** plus **OW** SQL. This is the B2B credit feature.

A credit export definition returns rows with a customer id (`customerId`, `Shopify Customer Id`, or `shopify_customer_id`), `creditLimit`, and `customerBalance`. Shopwise walks Shopify customers, reads the same integer customer metafield used for one-to-one matching, and writes the figures onto customer metafields. Separate mode uses a credit-limit metafield and a balance metafield. Combined mode uses one metafield.

Shopwise does not hide a payment method, and it does not stop checkout. A B2B checkout app (the docs name Sparkler) has to read those metafields. Online invoices and a customer portal are **FORK**. The docs say to scope that separately.

## Notifications, SMTP, and logs

**CONFIG.**

- The integration notification address receives mail when an order fails, when an export id is wrong, when a token refresh fails, and when a status string is unmapped.
- SMTP is per shop: host, port, username, password, secure, from, reply-to, subject, HTML template, and an enable switch. Failure mail goes out through that shop's SMTP.
- Log Manager stores info, warning, and error rows per shop. Types include order sync failure, missed-order catch-up, stock, product, status, credit, partial fulfilment, fulfilment quantity mismatch, and the balance adjustment.

There is no Slack, WhatsApp, or phone path in the app. Support for the product itself is the Asana form on the customer docs, which is outside this brief.

## Billing

**IN** for the shared app. A fork that is a private custom app often drops this.

- Plans live in the database (`SubscriptionPlan`, `Feature`). The seed that created them is commented out. The customer support page describes the app fee as £189 to £269 plus VAT per month.
- The billing screen can start a recurring Shopify subscription and a one-time charge. A shop's first subscription is offered 14 trial days. A development store (`partnerDevelopment`) is billed as a test charge.
- A whitelist table bypasses the feature check for named shops.
- The running sync paths check a single feature code, `sync_orders`. They do not check separate codes for stock, status, or products.

## OrderWise session Shopwise expects

**OW.** Shopwise will misbehave if the session is wrong. The customer docs ask for:

- A new eCommerce session per Shopify store. Transfer type Web Service. Export off. Schedule every 5 minutes. A dedicated OrderWise user on the imported orders.
- Show sales price inc. tax on.
- Use delivery method system tax code if not provided. Use variant system tax code if not provided.
- Add delivery address if not found. Add customer contact if not found.
- Use variant stock location if the default is not available. Override variant disallow.
- All customer validation options ticked.
- The two balance header records, descriptions exact.
- API export definitions permitted for the API user. Stock, status, and product SQL are the merchant's, with the column names in the docs left unchanged (`sku`, `freeStock`, `StocklocationId`, `orderNumber`, `orderStatus`, `trackNumber`, `trackingLink`, and so on).

Order, stock, status, and product sync are independent. Orders need payment mapping, shipping mapping, and a customer mode. The three exports can be added later by filling in their ids.

## Code in the repository that is not the live Shopwise product

**UNUSED.** Safe to ignore when deciding what Shopwise already offers a normal merchant. Relevant only if the fork is cut from this repository and someone turns these routes back on.

- Clinic manager. A per-shop list of clinics (name, code, address, phone). The nav link is commented out. `api/verify-clinic-code` and `api/clinic` exist for a storefront check. Order tagging for `clinic_code` and `wholesale` still runs inside the live order webhook.
- Advanced order listing, and an Excel export of orders. The export filters by date, type, clinic code, customer id, customer email, fulfilment status, and financial status. It reads a single shop from environment variables (`SHOP`, `SHOPIFY_ADMIN_API_TOKEN`), not from the signed-in merchant.
- Separate Shopify app toml files for a clinic app and a Clarity Pharma app. Those are other deployments of this codebase, not extra Shopwise features.
- The home page slider says the app works with Etsy, Amazon, eBay, and Walmart. There is no connector for those. Shopify is the only channel.

## Already hardcoded in the shared app

**HARDCODED.** These are the existing scars. A new client's version of any of them is **FORK**, done in the copy.

- Tracking company `FedEx` when the order tag is `b&q`, otherwise `Other`.
- Tag prefix `orderWiseID_`.
- Balance record descriptions `Shopwise round discount don't delete` and `Shopwise round surcharge don't delete`.
- Wholesale and clinic tags (`wholesale`, `clinic_code`, `clinic_id_`, `patient`, `clinic`) applied on the Shopify order during import.
- `systemOrderType` fixed at 1.

## Treat these as extra on a fork

If a requirement is any of the following, it is new work on the copy. It is not a Shopwise setting.

- Holding an order out of OrderWise on the first webhook by tag, sales channel, email domain, or marketplace (B&Q, Amazon, eBay, and similar). The exclusion list only affects the catch-up.
- Passing order notes, note attributes, line properties, or a warranty parent link into OrderWise.
- Writing analysis fields other than one order type id chosen from a tag.
- Choosing the OrderWise delivery method, payment method, customer, or stock location with any rule other than the exact code or id mappings above.
- More than one shipping line, more than one payment, split tenders, or partial payments.
- Per-line or multi-parcel fulfilment, a second tracking number, a carrier map, or a partial refund.
- Status updates for orders older than five days.
- Stock that respects Shopify's committed quantity, or stock pushed from Shopify back to OrderWise.
- Creating products only as drafts, or updating products without ever creating them, as a setting. The current create path has no such switch.
- Customer-specific or quantity-break prices, price lists, or catalogues.
- Blocking checkout when credit is exhausted. Shopwise only writes metafields.
- Invoices, statements, or a customer portal.
- A different success tag, or tags that vary by shop.
- Matching customers by a rule Shopwise itself evaluates (email, postcode, account number in a text field). Text metafields fail. Anything beyond "send this integer, or send no id" is OrderWise's session or new code.
- Scheduled jobs inside the app, a queue, or a retry that ignores the `sync_failed` tag. Today a failure tags the order and the catch-up will not pick it up until a person removes the tag, and only inside the lookback.
- Anything that must differ per client and would be edited in the shared scripts. That is the case for copying Shopwise rather than changing it.
