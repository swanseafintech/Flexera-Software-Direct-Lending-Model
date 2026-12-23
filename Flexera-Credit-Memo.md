# Flexera credit memo

Dylan O'Connor, December 2026

**Recommendation.** I would lend at a spread of 475bps (4.75% above the base rate), but only with extra protections. About 60% confident.

## The deal

In August 2025, a KKR-led group of 20+ lenders gave Flexera about $3bn of new loans. Flexera used them to repay $1.95bn of older debt and to pay a dividend to its owner, Thoma Bravo (the "sponsor").

Flexera is a software company that helps companies work out how much they spend on their other software licences.

## Main assumption

Flexera's earnings (EBITDA, roughly yearly operating profit) stay stable because customers rarely leave. This is an assumption: the model has no source for the churn rate, where churn means customers leaving. Flexera is hard to replace once it is wired into a customer's systems. Switching is costly and disruptive, even if a rival is cheaper.

The 50% cash sweep and the 7% growth rate are also analyst assumptions, not reported figures. A sweep means that a set share of spare cash goes to repaying the loan. Nothing public states Flexera's actual sweep.

## If things go badly (EBITDA falls 5% a year)

- Interest coverage falls to 1.17x by FY2032. Earnings cover the interest bill, but only just.
- Interest is still paid, but the loan ends up weak. From FY2030, the year's cash flow no longer covers the required repayments, so the cash balance is run down to $4.8m by FY2032. Debt compared with earnings (net leverage) rises to 10.9x.
- The leverage test (covenant) trips in FY2028. Net leverage hits 9.19x against a maximum of 8.5x.

So the loan survives the downside, but in poor shape. I should not claim it is safe.

## Protections I would ask for

1. **A leverage covenant with headroom.** The covenant caps debt relative to earnings. The cap is set about 28% looser than the base case, so ordinary misses do not trip it. That cushion protects Flexera and Thoma Bravo, not KKR. KKR's protection is the trigger: when leverage crosses the cap, the lenders can force a renegotiation.
2. **A hard cap on addbacks.** Addbacks are one-off costs, such as legal fees and restructuring, that the company adds back to show higher "adjusted" earnings. Too many addbacks make leverage look lower when Flexera has not earned an extra dollar. A fixed percentage cap stops this. This is the main risk to the loan: the covenant only protects lenders if reported EBITDA is honest.
3. **A bigger sweep (75% instead of an assumed 50%).** In the base case, FY2032 gross leverage falls from 4.0x to 3.6x, but net leverage barely moves (3.22x to 3.17x), because net leverage already counts cash. It does not fix the downside. It also leaves less cash in reserve: in the downside case the cash balance ends FY2032 $6.3m below zero, so Flexera would need to borrow from its revolver.

## What I give up at 475bps

Each extra 25bps of spread would pay the lenders about $6.8m in year one. I accept the low end of comparable deals (475bps to 550bps) because the covenant trips in FY2028, about two years before cash flow falls short in FY2030, which gives lenders time to negotiate. The risk is that the downside case is still weak. I am about 60% confident in this call. If the covenant could not be agreed, I would ask for more spread.

## References

Bloomberg Law. (2025, August 13). *KKR leads $3 billion private debt deal for Thoma Bravo's Flexera*. https://news.bloomberglaw.com/private-equity/kkr-leads-3-billion-private-debt-deal-for-thoma-bravos-flexera

Octus. (n.d.). *KKR leads 20+ lender group to raise multibillion-dollar unitranche for Flexera refi*. https://octus.com/resources/articles/kkr-leads-20-lender-group-to-raise-multibillion-dollar-unitranche-for-flexera-refi/

Secured Finance Network. (2025, August 14). *KKR said to lead $3B private debt deal for Thoma Bravo's Flexera*. https://www.sfnet.com/home/industry-data-publications/the-secured-lender/tsl-express-daily-articles-news/tsl-express-daily-articles-news/2025/08/14/kkr-said-to-lead-$3b-private-debt-deal-for-thoma-bravos-flexera

Thoma Bravo. (2025, August 19). *KKR leads financing for Flexera recapitalization*. https://www.thomabravo.com/press-releases/kkr-leads-financing-for-flexera-recapitalization

Model figures (leverage, coverage, covenant, cash) come from the author's model in this folder. The comparable-deal range of 475bps to 550bps comes from a small comparison set that is not published here.
