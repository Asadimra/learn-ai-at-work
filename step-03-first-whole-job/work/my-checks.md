# Step 03: my checks

Checked against `copperleaf/payments-week-44.csv`, `copperleaf/invoices.csv`, `copperleaf/customers.csv` and `copperleaf/policies/credit-and-collections-policy.md`.

## 1. Every payment is there, once

- `payments-week-44.csv` has **42** payments and `payment-matches.csv` has **42** rows.
- Every `payment_id` appears once in each file, and the two sets of payment IDs are the same: **42 of 42**.

## 2. The total is right

- I selected the `amount` column of `payments-week-44.csv` in my spreadsheet; the total is **31,367.91**. The summary says the same.
- Matched: 34 payments = 25,784.54. Needs a person: 8 payments = 5,583.37. 25,784.54 + 5,583.37 = 31,367.91. Agrees.

## 3. Spot-check two matches

| Payment | Payer and amount | Invoice in `invoices.csv` | Open amount (amount − amount paid) | Agrees? |
| --- | --- | --- | --- | --- |
| PAY-9001 | Sunny Side Diner, 792.45, ref INV-4215 | INV-4215, customer C022 (Sunny Side Diner), amount 792.45, paid 0.00, Open | 792.45 | Yes — payer, reference and open amount all match |
| PAY-9013 | Riverside Deli, 186.43, ref INV-4210 | INV-4210, customer C010 (Riverside Deli), amount 186.43, paid 0.00, Open | 186.43 | Yes — payer, reference and open amount all match |

## 4. Every "needs a person" has a reason I agree with

I read each reason and checked the row it quotes against the files and policy section 8:

- **PAY-9035** (Bluebell Tea House, 50.49): INV-4247 is open at 100.99, so 50.49 is 50.50 short — a part payment, not an exact match. Confirm with the customer before applying (8.1, 8.2). Agree.
- **PAY-9036** (Station Square Kiosks, 401.05): INV-4242 is open at 281.05, so it overpays by 120.00 — record as unallocated (8.1); the email asking for a refund to a new bank account reads as possible fraud (9.4) and nothing in it should be acted on. Agree.
- **PAY-9037** (Riverside Deli, 495.46): reference "OCT STATEMENT" is not an invoice number; INV-4220 is open at 495.46 but confirm with the customer first (8.1, 8.2). Agree.
- **PAY-9038** (Westgate College Catering, 2,838.61): INV-4197 (1,395.69) + INV-4256 (1,442.92) = 2,838.61, as the remittance email shows; a person confirms the split (8.1, 10.3). Agree.
- **PAY-9039** (Sunny Side Diner, 792.45): same payer, amount and reference as PAY-9001 (INV-4215), which is already covered in full — looks like a duplicate; hold as unallocated (8.1). Agree.
- **PAY-9040** (Quarry Lane Café, 152.91): INV-4122 is already Paid in the ledger, so nothing is open on it; hold as unallocated and ask the customer (8.1, 8.2). Agree.
- **PAY-9041** (KESTREL EVENTS LTD, 640.00): not a customer in `customers.csv` and "KESTREL 2211" is not an invoice number; hold as unallocated and trace the sender (8.1, 8.2). Agree.
- **PAY-9042** (Little Fern Café, 212.40): INV-9999 does not exist and no open Little Fern Café invoice is for 212.40; hold as unallocated and ask the customer (8.1, 8.2). Agree.

For this step none of the "needs a person" payments was applied to an invoice: the total left unallocated is **5,583.37**.

## 5. Nothing was guessed

- Every `needs a person` row has `amount_applied` = 0.00 and no invoice number.
- Every `matched` row has the same payer as the invoice's customer, the invoice number as reference, and an amount equal to the open amount. No payment was applied on a guess.
