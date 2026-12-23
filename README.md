# Flexera leveraged credit model

**Recommendation: lend at 475bps over the base rate, only with a leverage covenant, an addback cap and a larger cash sweep. About 60% confident.**

A student credit model of the August 2025 recapitalisation of Flexera Software (sponsor: Thoma Bravo; lead lender: KKR). Built from public information. Work in progress. Not investment advice, and not affiliated with any company named.

## Base case and downside

| Measure | Base (EBITDA +7% a year) | Downside (EBITDA -5% a year) |
|---|---|---|
| Net leverage, FY2028 (maximum 8.5x) | 6.06x, pass | 9.19x, breach |
| Net leverage, FY2032 | 3.22x | 10.89x |
| Interest coverage, FY2032 | 3.04x | 1.17x |
| Cash balance, FY2032 | $415.4m | $4.8m |

Term loan leverage at close: 8.3x reported EBITDA of $328m.

## Three assumptions

1. Reported (adjusted) EBITDA is a fair measure of earnings.
2. Customers rarely leave. There is no public churn figure.
3. The sponsor accepts the protections at 475bps.

**Largest risk:** loose addbacks. If EBITDA were overstated, the covenant could pass when it should fail.

## Files

- [Flexera-Credit-Model.xlsx](Flexera-Credit-Model.xlsx): operating case, debt schedule, covenant test, cash sweep and exit
- [Flexera-Credit-Memo.md](Flexera-Credit-Memo.md): one-page lending view

## Try the cases

On the Assumptions tab, set C31 (EBITDA growth) to -5% for the downside, or C43 (cash sweep) to 75%.

## Limits

- Covenant levels, growth, margin, sweep and exit multiple are analyst assumptions.
- The model uses the 4.75% spread at close. Some lender filings dated 31 December 2025 show 4.50% on parts of the loan. Not reconciled.
- The all-in rates used to set the base rates (8.60% USD, 6.68% EUR) come from a lender filing and have not been re-checked.
- The exchange rate is held flat and the revolver is not drawn.

## Note on tools

Built with help from AI tools, used for the model, checking and drafting.
