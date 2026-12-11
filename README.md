# UK income tax and National Insurance rates by tax year

Small, free dataset of UK Income Tax bands and employee Class 1 National Insurance rates, copied from GOV.UK pages.

## Files
- `income-tax-bands.csv`: Income Tax bands, England, Wales and Northern Ireland (not Scottish rates). One row per band, with the source URL on each row.
- `employee-ni-rates.csv`: employee Class 1 NI rates by category letter and weekly earnings band, 2026-27. Source URL on each row.
- `source.json`: sources, licence and fetch date.
- `LICENCE-OGL.md`: licence statement.

## Sources (per figure)
- Income Tax 2026-27 and 2025-26: https://www.gov.uk/income-tax-rates
- Employee NI 2026-27: https://www.gov.uk/national-insurance-rates-letters

Fetched 11 December 2026. Figures are as printed on those pages.

## Coverage and what is left out
Caveat: earlier income tax years (before 2025-26) are not included and have not been checked. The National Insurance rows cover 2026-27 only, with no 2023-24 or other earlier-year data.
Only figures read from the pages above are included: Income Tax for 2026-27 and 2025-26; employee NI for 2026-27 (category letters C, K and S show "N/A" on GOV.UK and are omitted).
Left out, not yet verified from gov.uk: earlier tax years, Scottish Income Tax, employer NI, self-employed (Class 2/4) NI, and the 2025-26 NI table. Convention: "from" is the first pound above the previous band's upper limit (the page's "over £125,140" gives 125141 for both years). Unverified: the 2025-26 rows were not re-checked against a GOV.UK previous-years page on 11 December 2026 (source tried: https://www.gov.uk/income-tax-rates only), so treat them as unverified.
Always check the linked GOV.UK page for the current position. This is not tax advice.

## How to use
Open the CSVs in any spreadsheet, or load with any CSV reader. Amounts are GBP. NI bands are weekly earnings as printed by GOV.UK (monthly equivalents are on the source page).

## Licence
Contains public sector information licensed under the Open Government Licence v3.0 (https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). Source: GOV.UK / HMRC.
