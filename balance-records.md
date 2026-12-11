# Balance records

Each OrderWise company needs these two header records before ShopWise imports orders. ShopWise looks them up by description. The description has to match exactly, including the words "don't delete".

Create both under the OrderWise discount and surcharge records used by the eCommerce session. Do not delete or rename them.

## Shopwise round discount don't delete

* Type: discount
* Amount: fixed amount, not a percentage
* Value: gross
* Tax code: T0

ShopWise sends this when the product lines plus delivery are higher than the Shopify order total. OrderWise subtracts the amount.

## Shopwise round surcharge don't delete

* Type: surcharge
* Amount: fixed amount, not a percentage
* Value: gross
* Tax code: T0

ShopWise sends this when the product lines plus delivery are lower than the Shopify order total. OrderWise adds the amount.

## What ShopWise sends

* Each full Shopify line is taken as a line total: catalogue price times quantity, minus that line's discounts. Tax is added only when the Shopify price does not already include it.
* That total is sent as a unit price. Where it does not divide evenly by the quantity, ShopWise sends two lines for the same variant. One unit carries the leftover pennies. A £10.00 line for 3, after a 1p discount, is 2 at £9.99 and 1 at £10.01.
* A line split across stock locations shares the same line total. The leftover pennies sit on a quantity of 1 at one location.
* `orderGross` and the payment stay as Shopify's `total_price`.
* Delivery is the first shipping price minus shipping discounts.
* If the lines plus delivery still do not equal `total_price`, ShopWise adds one `orderDissurs` entry for the difference. There is no cap. The amount is gross (`grossDiscount: true`). The records above are T0, so OrderWise does not add VAT on top.
* When the figures already match, no discount or surcharge is sent.
* A partly fulfilled line keeps the previous unit-price calculation. Any gap on that order is still posted on the discount or surcharge.
* The eCommerce session must keep **Show sales price inc. tax** on. ShopWise sends `itemGross` only, with `calculateLineSystemPrice` false.
* ShopWise does not send tax codes. Keep **Use Delivery Method system tax code** and **Use CVariant system tax code** ticked on the session, or OrderWise can reject the order with a 400. OrderWise works out VAT from the gross amount using those fallbacks. It does not use Shopify's VAT figure, so a penny or two on the VAT line is normal, and a discount percentage in OrderWise may not match Shopify's displayed percentage exactly. The order total should still match Shopify.

## Check after go-live

Import one order whose lines are a few pence over Shopify's total, and one whose lines are a few pence under. OrderWise's order total must equal Shopify's `total_price`, with no extra VAT on the balance line.

## Next steps

1. **[Session Setup](session-setup.md)** — create the eCommerce session these records belong to
2. **[Orderwise Integration](orderwise-integration.md)** — connect the shop and send a test order
