# BetSorted promo drift scan: December 2026

Run date: 2026-12-07 (weekly autopilot, first Monday of the month).

## Method and limits

- Scope: the top 8 operators by `rank` in `data/sites.json`.
- Operator sites could not be loaded directly from the autopilot sandbox (outbound connections to operator domains were refused). Evidence below comes from search-engine snippets restricted to each operator's own domain.
- Snippets are not the live T&Cs page and several are undated or conflict. No figures in `data/operators.json` or `data/sites.json` were changed this run.
- Each item needs a manual check on the live promotions/T&Cs page before the data files are updated.

## Prioritised drift list

| # | Operator | Our figure | Signal on operator domain | Change size | Priority |
|---|----------|------------|---------------------------|-------------|----------|
| 1 | Sportingbet (rank 1) | Sports match up to R2,000; casino Triple up to R3,000 | "Signature Welcome Pack": 100% deposit match up to R15,000, paid in 10 parts, 10x sports wagering at min odds 1.90, R50 min deposit within 7 days, R200 for full pack. Triple up to R3,000 also still appears. | 7.5x on the sports match. **Over 3x: verify before changing.** | High |
| 2 | Hollywoodbets (rank 3) | Coming soon | R25 sign-up bonus plus 50 free spins (Spina Zonke, 60c each). Free spin win cap and wagering conflict between pages (R1,200 at 5x vs R600 at 10x). | Fills a gap | High |
| 3 | World Sports Betting (rank 7) | Coming soon | R50 free bet on request within 72 hours; 100% first deposit match up to R10,000 as a betting voucher, 5x wagering at odds 5/10+. Pages undated. | Fills a gap | Medium |
| 4 | Supabets (rank 4) | R50 free bet + 100 free spins + up to R5,000 | R50 sign-up free bet; first deposit match 100% up to R2,000 in the main terms. An older page shows R5,000. Wagering terms conflict (3x-5x, 11/10 to 2/1). | Possible decrease R5,000 to R2,000 | Medium |
| 5 | 10bet (rank 6) | 100% match: R5,000 on offers page, R3,000 in welcome terms | Recent 10bet pages (about 48 days old) show 100% up to R5,000, R50 min deposit, 6x (deposit plus bonus) at min odds 2.00, 30 days. R3,000 pages look older. | Could resolve to "100% up to R5,000" | Medium |
| 6 | Play.co.za (rank 5) | Up to R9,000 across 3 published R3,000 caps | Sportsbook T&Cs: 75%-125% match on deposits up to R3,000 for 1st, 2nd and 3rd deposits; 9x bonus wagering, min odds 1.8. | No drift | Low |
| 7 | Betway (rank 2) | 10 free spins + 10 free flights + R10 free bet | Welcome Pack: 10 free spins, 10 free flights, R10 free bet. R50 wager needed to qualify. | No drift | Low |
| 8 | Gbets (rank 8) | R50 free bet + 50 free spins | R50 free bet + 50 free spins (Gates of Olympus) after verification. Separate page mentions up to R8,000 in deposit matches. | No drift on the standard offer | Low |

## Sources (operator domains only)

- Sportingbet: https://www.sportingbet.co.za/en/engage/lan/google/welcome-bonus
- Betway: https://offers.betway.co.za/home, https://www.betway.co.za/terms-and-conditions
- Hollywoodbets: https://www.hollywoodbets.net/promotions
- Supabets: https://betwith.supabets.co.za/support/bonus-terms/, https://new.supabets.co.za/bonus-terms
- Play.co.za: https://sportsbook.play.co.za/welcome-promotions-tcs
- 10bet: https://www.10bet.co.za/promotions/welcome-bonus/, https://www.10bet.co.za/promotions/offers/
- World Sports Betting: https://wsb.co.za/promotions.php?item=LGwelcomebonus
- Gbets: https://www.gbets.co.za/terms-and-conditions-r50-free-bet

## Other content issue found

- `blog/springboks-vs-all-blacks-usa-betting-guide-september-2026.html` and `blog/springboks-vs-all-blacks-baltimore-betting-guide-september-2026.html` look like they target the same match. Consider merging one into the other to avoid cannibalisation.
