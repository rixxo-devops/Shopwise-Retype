---
label: Promised date
description: How ShopWise sets the OrderWise promised date when it creates an order.
---

# Promised date

The promised date is the date OrderWise uses for despatch planning. ShopWise sets it when a new order is created in OrderWise. Each Shopify store has its own setting, under **Additional settings**, in the **Promised date** group.

The choice applies only to orders imported after you save it. Orders already in OrderWise keep the promised date they were given.

## Order date

This is the default for every store.

ShopWise sets the promised date to the date the order was placed in Shopify, in UK time. An order placed on 14 December is promised for 14 December.

An order placed at 23:50 UK time still uses that calendar day, even if ShopWise imports it after midnight.

## Order date + X days

ShopWise starts from the Shopify order date and counts forward the number of days you enter.

* **Number of days** takes a whole number from 1 to 365. A blank value, zero, a negative number, a decimal, text, or a number above 365 is rejected and the setting is not saved.
* **Exclude Saturdays** and **Exclude Sundays** appear under the number. Both are ticked by default.
* A ticked day is skipped. It does not count towards the number of days.
* The order date itself is not one of the days. Counting starts on the following day.
* Bank holidays count as normal days.
* Switching back to **Order date** hides the number and the tick boxes. Any number already stored is ignored until you choose **Order date + X days** again.

The weekdays in the examples below are for December 2026 and January 2027.

**Monday 14 December, plus 3 days, Saturday and Sunday excluded.** Tuesday 15, Wednesday 16 and Thursday 17. Promised date: 17 December.

**Friday 18 December, plus 3 days, Saturday and Sunday excluded.** Saturday and Sunday are skipped, then Monday 21, Tuesday 22 and Wednesday 23. Promised date: 23 December.

**Saturday 19 December, plus 3 days, Saturday and Sunday excluded.** The Saturday the order was placed is not counted. Sunday is skipped, then Monday 21, Tuesday 22 and Wednesday 23. Promised date: 23 December.

**Wednesday 30 December, plus 3 days, Saturday and Sunday excluded.** Thursday 31 December, Friday 1 January, then Saturday and Sunday are skipped, then Monday 4 January. Promised date: 4 January.

**Friday 18 December, plus 3 days, only Sunday excluded.** Saturday 19 counts, Sunday is skipped, then Monday 21 and Tuesday 22. Promised date: 22 December.

**Friday 18 December, plus 3 days, only Saturday excluded.** Saturday is skipped, Sunday 20 counts, then Monday 21 and Tuesday 22. Promised date: 22 December.

**Friday 18 December, plus 3 days, neither box ticked.** Saturday 19, Sunday 20 and Monday 21. Promised date: 21 December.

## Don't send promised date

ShopWise leaves the promised date out of the order it sends to OrderWise. The OrderWise eCommerce session then sets the date from its own rules.

Use this when the lead time is already configured on the eCommerce session and ShopWise should not replace it.

## Where the date is written

ShopWise writes the same promised date on the order header and on every order line. With **Don't send promised date**, the field is left off the header and off every line.

The order date and the required date are not changed by this setting.

A store with more than one Shopify shop sets the rule separately on each shop. Changing it on one shop does not change the others.

## Next steps

1. **[Orderwise Integration](orderwise-integration.md)** — the other settings ShopWise uses when it creates an order
2. **[Session Setup](session-setup.md)** — the eCommerce session that sets the promised date when ShopWise leaves it off
