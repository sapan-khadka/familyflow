# FamilyFlow — F3: Purchase Scheduling

## Steps 5–6 — Rules and Concrete Examples

| Rule | Examples (input → result) | Boundary |
|---|---|---|
| **R1 — Calculate daily closing balances.** Calculate balances in whole cents. Apply income, bills, and the proposed purchase on their respective dates. If a day has no income entries, use 0 cents for that day’s income. If it has no bill entries, use 0 cents for that day’s bills. | $100 opening balance + $120 income − $60 in bills − $90 purchase on the same day → $70 closing balance.<br>$10 opening balance + $5 income − $15 purchase with no bills that day → $0 closing balance. | The second example closes at exactly $0 and treats missing bill entries as 0 cents. |
| **R2 — Recommend the earliest feasible purchase date.** Check candidate dates from the earliest allowed date through the deadline, including both endpoints. Recommend the first date that keeps every projected daily closing balance at or above $0 from the opening balance date through the deadline. Display the recommended date in `YYYY-MM-DD` format. | A $50 purchase with a one-day window on Dec 4, 2026, a $50 opening balance that day, and no other entries → recommend `2026-12-04`.<br>Same inputs with a $49.99 opening balance → no feasible purchase date. | Exactly $0 qualifies. A closing balance of −$0.01 fails. The deadline is eligible. |
| **R3 — Report the first shortfall.** If no date is feasible, project the balances assuming the purchase occurs on the deadline. Report the first date with a negative projected closing balance in `YYYY-MM-DD` format and display the shortfall as a positive dollar amount. | A $50 purchase with a one-day window on Dec 4, 2026, a $49.99 opening balance, and no other entries → `2026-12-04`, $0.01 short.<br>With the purchase on its deadline, projected closing balances are $0 on Dec 2, −$8 on Dec 3, and −$20 on Dec 4, 2026 → `2026-12-03`, $8.00 short. | A closing balance of $0 is skipped. A closing balance of −$0.01 counts as a shortfall. |
| **R4 — Validate the purchase window.** If the earliest purchase date is after the deadline, reject the request and ask the planner to enter an earliest purchase date on or before the deadline. | Earliest date Dec 5, deadline Dec 5 → valid one-day window.<br>Earliest date Dec 6, deadline Dec 5 → date error asking the planner to correct the earliest date. | Equal dates are allowed. An earliest date one day after the deadline is rejected. |

## Step 7 — Acceptance Criteria

| ID | Given | When | Then | Traces to |
|---|---|---|---|---|
| F3-AC1 | On Dec 1, 2026, the opening balance is $100, income is $120, a bill is $60, and a purchase is $90. | FamilyFlow calculates the closing balance for that day. | The calculated closing balance is $70.00. | REQ-7, R1 |
| F3-AC2 | On Dec 4, 2026, the opening balance is $50. The purchase costs $50, the earliest date and deadline are both Dec 4, and there are no income or bill entries. | The planner requests a purchase schedule. | FamilyFlow displays `2026-12-04` as the recommended purchase date. | REQ-8, R2 |
| F3-AC3 | The opening balance is $100 on Dec 1, 2026. A $60 bill is due Dec 2, $120 in income is expected Dec 3, and a $90 purchase can be made Dec 1–3. There are no other entries. | The planner requests a purchase schedule. | FamilyFlow displays `2026-12-03` as the earliest feasible purchase date. | REQ-8, R2 |
| F3-AC4 | On Dec 4, 2026, the opening balance is $49.99. The purchase costs $50, the earliest date and deadline are both Dec 4, and there are no income or bill entries. | The planner requests a purchase schedule. | FamilyFlow displays “No feasible purchase date” and reports a shortfall of $0.01 on `2026-12-04`. | REQ-9, UC-2 flow 4a, R3 |
| F3-AC5 | The earliest purchase date is Dec 6, 2026, and the deadline is Dec 5, 2026. | The planner requests a purchase schedule. | FamilyFlow displays an error asking the planner to enter an earliest purchase date on or before the deadline. | UC-2 flow 2a, R4 |

## Step 8 — Function Interface

- `closingBalanceCents(openingCents, incomeCents, billsCents, purchaseCents)` → Returns the closing balance in whole cents.
- `generatePurchaseSchedule(budget, purchase)` → Returns a recommended date, a no-feasible-date result with the first shortfall date and amount, or a date validation error.

`budget` contains the opening balance, its date, and the dated income and bill entries. `purchase` contains the amount, earliest purchase date, and deadline. Pass all monetary amounts in whole cents. Both functions use only their inputs and can be tested without a browser or storage.

## Step 9 — Test Cases

All four cases use a purchase of 5,000 cents, an opening balance dated `2026-12-04`, a purchase window of `2026-12-04` through `2026-12-04`, and no income or bills.

| AC ID | Input | Expected result |
|---|---|---|
| F3-AC2 | Opening balance of 4,999 cents ($49.99), one cent below the boundary. | No feasible purchase date. Report a $0.01 shortfall on `2026-12-04`. |
| F3-AC2 | Opening balance of 5,000 cents ($50.00), exactly at the boundary. | Recommend `2026-12-04`. The projected closing balance is $0.00. |
| F3-AC2 | Opening balance of 5,001 cents ($50.01), one cent above the boundary. | Recommend `2026-12-04`. The projected closing balance is $0.01. |
| F3-AC2 | Opening balance of 7,500 cents ($75.00), an ordinary case. | Recommend `2026-12-04`. The projected closing balance is $25.00. |
