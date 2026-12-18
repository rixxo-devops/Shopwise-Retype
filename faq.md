# FAQ

Compiled from Shopwise support calls. Use this page for quick answers to common setup, sync, and configuration questions.

## Setup & Configuration

### How do I find the OrderWise API base URL?

It typically contains **AWAPI** in the URL path. If your OrderWise is hosted on a server, you can try appending `/awapi/docs` to test if the API is accessible. Once entered correctly in the app, the connection indicator will turn green to confirm it's working.

### Do I need a new OrderWise user for the integration?

Yes. Create a dedicated admin user in OrderWise (**System → Security → Users**) and assign it to your API user group. Name it after the website for easy identification (e.g. `uheat.com`). This keeps things clean and auditable.

### What is a session in OrderWise and why does the app need one?

An OrderWise session is effectively a dedicated "till" or shop channel. You must create a new session for each Shopify store integration — do not share sessions with other websites or channels, as this causes order numbering conflicts. Set the **Transfer Type** to **Web Service** under the Import Setup tab of the session.

### What session settings should I enable in OrderWise?

The key ones to turn on are:

- **Use delivery method system tax code if not provided**
- **Use variant system tax code if not provided**
- **Add delivery address to existing customer if not found**
- **Add customer contact to existing customer if not found**
- **Use variant stock location if default not available**
- **Override variant disallow settings**

The four customer validation options should also all be ticked. Keep **Show sales price inc. tax** on.

### What discount and surcharge records does ShopWise need before orders import?

Each OrderWise company needs two header records on the eCommerce session, looked up by an exact description:

- **Shopwise round discount don't delete** — fixed gross discount, tax code T0
- **Shopwise round surcharge don't delete** — fixed gross surcharge, tax code T0

Do not delete or rename them. ShopWise uses them when the product lines plus delivery do not match Shopify's order total. See [Balance records](balance-records.md).

### What interval should I set on the OrderWise session?

Set it to **5 minutes**. The app polls every 15 minutes for stock and status updates from its side, but the session interval controls how frequently OrderWise checks for incoming orders.

### I can't see "API Export Definitions" in my OrderWise — only "E-Commerce Export Definitions". Why?

This is a user permissions issue. Ask your OrderWise admin to check the API user group permissions and ensure the **API Export Definitions** module is ticked. Without this, stock and order status syncing cannot be set up.

### Can I launch with just order sync enabled and add stock/status/product sync later?

Yes. The modules are completely independent. You only need to configure payment mapping, shipping mapping, and customer matching to start syncing orders. Stock, order status updates, and product imports can be turned on later once configured.

## Order Sync

### How does the app match Shopify customers to OrderWise customers?

It works in cascade:

1. First by **OrderWise ID** (stored in a Shopify customer metafield)
2. Then by **email**
3. Then by **name and address**

If no match is found, it creates a new customer in OrderWise. You can pre-import your existing customer list to populate the metafield and avoid duplicates.

### What's the difference between single-customer mode and one-to-one customer matching?

**Single-customer mode** sends all orders through one named OrderWise customer account — typical for B2C businesses that don't need per-customer records.

**One-to-one mode** creates or matches an individual OrderWise customer per order, storing the OrderWise ID in a Shopify customer metafield. Most B2B clients use one-to-one.

For one-to-one matching to work, you must create a customer metafield in Shopify (for example `custom.customer_account_number`) and select it in the ShopWise customer ID settings field. This metafield **must** be of type **Integer** — using Single line text (or any other type) will cause customer sync to fail, which in turn can cause order sync to fail or retry incorrectly.

### How do I map payment methods?

The app auto-detects standard Shopify gateways (Shopify Payments, PayPal, Klarna). For each, you enter the corresponding OrderWise payment method ID (found under **System → Sales Order → Payment Methods** — enable the ID column in the grid).

If you have multiple Klarna variants, you may need to create a consolidated payment method in OrderWise or map each handle separately.

### How do I map shipping/delivery methods?

The app pulls all Shopify shipping methods. You map each to an OrderWise delivery method ID (**System → Sales Order → Delivery Methods**).

If using a third-party shipping rate app (e.g. ShipX), you'll need to check what rate IDs it outputs to Shopify — you can inspect these on a test order. If all your methods map to the same delivery method in OrderWise, you can set them all to the same ID to get started.

### Can I hold or delay certain orders from going into OrderWise?

Yes. Add an **exclusion tag** to orders you don't want synced. Any order tagged with that value won't be sent to OrderWise.

!!! note
The app's order lookback window is limited to **168 hours (7 days)**. If you remove the tag after that window, the order won't retroactively sync.
!!!

### Can the app handle orders that already come in from another channel (e.g. B&Q via Miracle)?

Not natively out of the box, but it's achievable. The recommended approach is to use Shopify automation to detect an identifier (e.g. email domain or tag) on marketplace orders and apply a tag, which the app can then exclude from syncing — or pass an analysis field value down to OrderWise to differentiate the source.

This is typically a custom build but is being considered as a generic feature.

### Does the app pass VAT/tax flags from Shopify orders through to OrderWise?

Yes — it passes exactly the values Shopify sends. If a line item has the taxable flag set to false, that goes down to OrderWise as-is. OrderWise must be configured to accept zero-tax lines; this is an OrderWise-side setting, not something the app controls.

ShopWise does **not** send tax codes on lines or delivery. Keep **Use delivery method system tax code if not provided** and **Use variant system tax code if not provided** ticked on the OrderWise session. If those are off, OrderWise can return a **400**. OrderWise calculates VAT from the gross amount the customer paid, using those fallback tax codes — not from Shopify's VAT figure. A penny or two on the VAT line is normal, and a percentage discount may not display as exactly the same percentage as in Shopify. The order **total** should still match Shopify. See [Session Setup](session-setup.md) and [Balance records](balance-records.md).

### What tag does ShopWise add after OrderWise accepts an order?

`orderWiseID_` followed by the OrderWise order number, for example `orderWiseID_1234567`. The prefix is fixed and cannot be changed per store. See [Orderwise Integration](orderwise-integration.md#order-tags).

### How are warranties, accessories and services sent to OrderWise?

Each add-on is sent as its own OrderWise line under its own SKU. ShopWise does not pass a parent link back to the appliance, so warranties are not tied to a parent product in OrderWise. Hidden line properties that start with an underscore (`_`) are ignored — they stay on the Shopify order and do not block import. See [Orderwise Integration](orderwise-integration.md#warranties-accessories-and-services).

### How does ShopWise set the promised date?

The promised date is the date OrderWise uses for despatch planning. By default ShopWise sets it to the Shopify order date, in UK time. Under **Additional settings**, in the **Promised date** group, you can count forward a number of days (Saturday and Sunday are excluded unless you untick them), or leave the date out so the eCommerce session sets it. ShopWise writes the same date on the order header and on every line. Orders already in OrderWise keep the date they were given. See [Promised date](promised-date.md).

### Can I pass order notes or custom fields through to OrderWise?

Yes, with customisation. Shopify doesn't have a standard location for custom order data, so the mapping needs to be defined based on your specific setup. Order notes can be mapped to customer notes in OrderWise; other fields depend on what analysis fields you have in OrderWise.

## Stock Sync

### How does stock sync work and how frequently does it update?

Stock is pulled from an OrderWise API export definition — a small SQL query — every **15 minutes**. The query is written to only return products where stock has changed in the last 15 minutes, to keep API usage low.

Rixxo provides a default export definition that you can customise to filter by product type, stock location, or other criteria.

### What if my Shopify SKUs don't match my OrderWise variant codes exactly?

The sync is SKU-to-SKU. If you use OrderWise's **alternate codes** feature (additional codes that resolve back to a master variant), those aren't included by default, but the export definition can be modified to include them. Raise this early in setup so it can be scoped.

### Can I filter which products get included in the stock sync?

Yes. The export definition is editable SQL. You can filter by stock location, product category, analysis fields, or any other OrderWise data. Rixxo can assist if you need help writing the SQL.

### Can stock sync update multiple Shopify locations?

Yes. Enable **multi stock location** in Stock Settings, map each Shopify location to an OrderWise stock location ID (**System → Global → Stock Locations**), and use the multi-location export SQL (which returns `sku`, `freeStock`, and `StocklocationId`). There is a separate SQL variant for manufactured/kit stock. See [Stock Updates](stock-updates.md#multi-stock-locations) for the queries and fulfilment behaviour — if a line needs stock from more than one location, ShopWise splits it into multiple line items, one per location.

### Does stock sync allow for stock Shopify has already committed?

No. ShopWise sets Shopify available quantity to the OrderWise free-stock figure and does not reduce it for stock Shopify has already committed. During a hold, or in the gap before an order reaches OrderWise, the next stock update can put that unit back on sale. Available matching OrderWise free stock — including in that window — is the expected result. See [Stock Updates](stock-updates.md#how-available-quantity-is-set).

## Product Sync

### Does product sync only update existing products, or does it create new ones too?

Both — by default. If a matching SKU exists in Shopify, it updates it. If no SKU is found, it creates a new product in a **disabled** state. If you don't want new products created automatically, this behaviour can be suppressed.

### Can I use product sync just to update prices, without syncing everything else?

Yes. The only required field in the export definition is **SKU**. If you only include SKU and price, the sync will just update prices on existing products. No other fields are mandatory.

### We manage products in Shopify and don't want OrderWise pushing changes. Can we turn this off?

Yes. Product sync won't run unless you've added an export definition ID to the configuration. If you leave that field blank, it simply doesn't run.

### How does product price sync work when a Shopify variant is on sale?

A variant is on sale when its compare-at price is higher than its selling price. While it is on sale, an OrderWise price update moves the compare-at price and leaves the sale price as it is. To end the sale, clear the compare-at price in Shopify and leave the selling price; the next product sync then writes the OrderWise price into the selling price. If the OrderWise price is lower than the live sale price, clear compare-at first — Shopify will not save a compare-at that is lower than the selling price. See [Product Updates](product-updates.md#sale-prices-and-compare-at).

### We have duplicate SKUs in Shopify (e.g. VAT and non-VAT variants of the same product). How does the stock sync handle this?

This is an edge case the app hasn't been specifically designed for. One viable workaround is to use OrderWise's alternate code feature — assign a different SKU to the zero-VAT variant, and include alternate codes in the export definition query so both variants get updated. This needs to be tested and scoped.

## Order Status & Dispatch

### How does the app update order status in Shopify when an order is dispatched in OrderWise?

It uses a second API export definition — a SQL query that returns orders where the status has changed in the last hour. You map OrderWise status names (e.g. "Invoice Waiting to be Printed", "Dispatched") to Shopify statuses (Fulfilled, Cancelled, etc.). The app polls this every **15 minutes**.

### Will tracking numbers be passed back to Shopify?

Yes, when OrderWise marks an order fulfilled. ShopWise fulfils the whole of the **first fulfilment** on the Shopify order and adds the tracking from that update. Fulfilment is at order level — it is not split by line or by part of a quantity, and a later parcel is not added as a second fulfilment. Only orders placed in the **last five days** are picked up. A warranty that does not ship usually sits on its own fulfilment and is not closed separately, so the order can stay partially fulfilled. See [Order Status Mapping](status-mapping.md#fulfilment-behaviour).

## Credit & B2B

### Can the app sync OrderWise credit account balances to Shopify so customers can't over-order on credit?

Yes. The app syncs available credit and credit used from OrderWise to Shopify customer metafields. A compatible Shopify B2B app (e.g. Sparkler) then reads those fields at checkout — if available credit is zero or negative, the credit payment method is hidden. The credit data stays in sync automatically.

### Can customers view and pay invoices online rather than receiving them by email?

This is a frequently requested feature. The recommended approach is to find a suitable Shopify portal solution, then integrate it with OrderWise through the app to surface invoice data. Treat it as a separate scoping project once your core integration is stable.

## Multiple Stores & Marketplace Channels

### Can one OrderWise instance connect to multiple Shopify stores?

Yes. Each store is configured independently with its own session and credentials.

### Can Shopwise connect to eBay or Amazon directly, or only Shopify?

The app connects OrderWise to Shopify. If you're currently using Shopify as middleware to push to eBay (e.g. via Trunk), that setup continues to work alongside the app. Direct OrderWise-to-eBay/Amazon connections are possible but would be a separate integration discussion.

---

**Still stuck?** Check the [Troubleshooting Guide](troubleshooting.md), then raise a ticket on the [ShopWise support form](https://form.asana.com/?k=b0S6P7EyAUXfP-KHvlFWRQ&d=1148996136280884). Do not email `support@rixxo.com`. See [Support and SLAs](support.md).
