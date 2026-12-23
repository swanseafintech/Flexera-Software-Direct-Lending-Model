# Private credit: a crash course

Using the August 2025 Flexera financing as the worked example. No finance background needed. Read it with [the model](Flexera-Credit-Model.xlsx) open.

For learning only. Not investment advice, and not affiliated with any company named.

## 1. What private credit is

A company can raise money by selling part of itself (**equity**) or by borrowing (**debt**). Large company loans were traditionally arranged by banks and sold on to many investors (a **syndicated loan**). Since the 2008 crisis, investment firms have increasingly lent directly to companies and held the loans themselves. That is **private credit**, and its largest part is **direct lending**.

A lender thinks differently from an owner. An owner asks how much the company could be worth. A lender asks: will I get my money back with interest, and what happens if things go wrong? The lender's gain is capped and the loss is not small, so the work centres on the downside.

## 2. Who is who

| Role | Meaning | In this deal |
|---|---|---|
| Borrower | The company that owes the money | Flexera, a software company that tracks what firms spend on software |
| Sponsor | The private equity firm that owns the borrower | Thoma Bravo |
| Lender | Whoever provides the loan | A group of 20+ lenders led by KKR |

## 3. What happened

The new loans repaid $1.95bn of older debt due in 2028 and paid a dividend to Thoma Bravo.

| Part | Size | Price |
|---|---|---|
| US dollar term loan | About $2.03bn | SOFR + 4.75% |
| Euro term loan | €590m | EURIBOR + 4.75% |
| Revolving credit facility | $150m | Not drawn in the model |

The loan matures on 16 August 2032.

A **dividend recapitalisation** means borrowing to pay the owners. The owner takes cash out without selling. For the lender, debt goes up and the business is no stronger, so it is the first thing to question.

## 4. Words you need

- **SOFR / EURIBOR:** benchmark interest rates for dollars and euros. They move, so the interest bill moves.
- **Spread:** the lender's margin on top of the benchmark. 1 basis point (bps) is 0.01%.
- **Term loan:** a fixed sum borrowed until a set date. **Revolver:** a credit line that can be drawn and repaid, like an overdraft.
- **First lien:** first claim on the company's assets if it fails. Behind it come second lien, subordinated debt, then equity.
- **EBITDA:** earnings before interest, tax, depreciation and amortisation. A rough measure of what the business earns before financing.
- **Capex:** spending on long-lived things. **Net working capital:** cash tied up in day-to-day trading.
- **Amortisation** (in a loan): required repayments of the amount borrowed. Here about 1% a year.
- **Cash sweep:** a rule that some share of spare cash must repay the loan early. The model assumes 50%.
- **CFADS:** cash flow available for debt service. It is normally measured *before* interest and repayments.

One warning about the model: its CFADS line has **already had interest taken off**. It is really the cash left after interest, available for repayments.

## 5. Why euros as well as dollars

A company earning euros but owing dollars suffers when the euro falls. Borrowing some in euros offsets that (a **natural hedge**), and it can also attract European lenders. This is the usual reason for such a split; I have no statement from Flexera giving it. The model holds the exchange rate flat.

## 6. The four tabs that matter

1. **Operating Case:** the business on its own, with no debt.
2. **Debt Schedule:** what is owed, what it costs, and the ratios.
3. **CFADS & Paydown:** how much cash is left and where it goes.
4. **Exit & Returns:** what the company might be worth at maturity, less what it owes. For a lender this shows the **equity cushion**: value that must be lost before the loan is.

Interest is charged on the balance at the start of each year. Using the average balance would make interest depend on itself (a **circular reference**). The simpler method slightly overstates interest, which errs on the cautious side.

## 7. The two ratios

**Leverage** = debt ÷ EBITDA. At close, term loans of about $2.72bn against $328m of adjusted EBITDA give **8.3x**. That is high. Software can carry more debt than many sectors because revenue recurs, customers find it hard to switch and capex is low.

**Net leverage** = (debt − cash) ÷ EBITDA.

**Interest coverage** = EBITDA ÷ cash interest. In the first forecast year it is **1.59x**, so there is limited room for error.

## 8. Addbacks

**Adjusted EBITDA** adds back costs the company says are one-off, such as restructuring or deal fees. The $328m used here is already an adjusted figure.

Suppose $50m of it were not real. EBITDA would be $278m and leverage 9.8x instead of 8.3x. The debt is the same; only the definition changed. Always ask what is inside the EBITDA figure.

## 9. Covenants and headroom

A **covenant** is a promise in the loan agreement. A **maintenance covenant** is tested regularly. An **incurrence covenant** is tested only when the company does something, such as borrow more. A loan with no maintenance covenant is **cov-lite**.

**Headroom** is how far the borrower is from breaking the covenant. It is the borrower's cushion. The lender's protection is what happens at the line: the right to negotiate before a payment is missed.

The model *assumes* a net leverage maximum that starts at 10.5x and steps down to 4.5x, set 28% above the base case. The real loan terms are not public.

## 10. Is it a good loan? Five questions

1. What does the company do, and why would customers stay?
2. What could realistically go wrong?
3. How far can earnings fall before interest is not covered?
4. Is the spread enough for that risk?
5. What protection would you ask for?

## 11. Try it yourself

On the Assumptions tab, C31 is EBITDA growth.

1. Set it to -5%. Find the first year the covenant trips, and interest coverage in FY2032.
2. Lower it until FY2032 interest coverage reaches 1.0x.
3. Set it back to 7%.

<details><summary>Answers</summary>

1. The covenant trips in FY2028. FY2032 coverage is 1.17x.
2. About -7.05% a year. This is where earnings stop covering interest. Cash trouble can start earlier, because repayments also need paying.

</details>

## Sources

Bloomberg Law. (2025, August 13). *KKR leads $3 billion private debt deal for Thoma Bravo's Flexera*. https://news.bloomberglaw.com/private-equity/kkr-leads-3-billion-private-debt-deal-for-thoma-bravos-flexera

Octus. (n.d.). *KKR leads 20+ lender group to raise multibillion-dollar unitranche for Flexera refi*. https://octus.com/resources/articles/kkr-leads-20-lender-group-to-raise-multibillion-dollar-unitranche-for-flexera-refi/

Thoma Bravo. (2025, August 19). *KKR leads financing for Flexera recapitalization*. https://www.thomabravo.com/press-releases/kkr-leads-financing-for-flexera-recapitalization

Loan margin and maturity also appear in lenders' public filings with the U.S. Securities and Exchange Commission.
