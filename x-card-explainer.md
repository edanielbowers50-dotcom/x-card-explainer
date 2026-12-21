# X Card — concise explainer

## Who is who

- **X Payments LLC** operates X Money inside the X app; it is not a bank.
- **Cross River Bank, Member FDIC** holds the money.
- **Cross River Bank** issues the X Card.

## Card

- Visa debit card, not credit.
- A virtual card is issued after approval.
- The virtual card can be added to Google Pay or Apple Pay.
- A physical metal card can be ordered.

## Money flow

1. Add money.
2. The balance is recorded in X Money at Cross River Bank.
3. A tap or purchase requests funds from the available balance.
4. The purchase is declined if the available balance is zero or insufficient.

The wallet token or virtual card number does not hold money by itself.

## Ways to add money

- Linked bank account transfer
- Debit card load
- Direct deposit using the routing and account numbers assigned to X Money

## Ledgers

| Ledger | What it represents | Can it pay? |
|---|---|---|
| Money ledger | Real spendable balance at Cross River Bank | Yes |
| Token ledger | Virtual card number / DPAN in a wallet | Routes authorization only |
| Points / cashback ledger | Rewards | No, until redeemed under program terms |

## Consistency check

The supplied facts are internally consistent: the card is described as debit, funding comes from a bank-held balance, the wallet token routes payment, and rewards remain separate from spendable money.

**Verification status:** live external fact-checking could not be completed because outbound DNS access was unavailable. Confirm current eligibility, fees, deposit insurance coverage, and reward terms in official X Money and Cross River disclosures.
