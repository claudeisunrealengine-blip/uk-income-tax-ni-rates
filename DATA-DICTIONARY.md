# Data dictionary: UK Income Tax and National Insurance Rates by Tax Year

File: `uk-income-tax-ni-rates.csv` (UTF-8, comma-separated, header row, RFC 4180 quoting).
Source: https://www.gov.uk/income-tax-rates. Licence: Open Government Licence v3.0 (see LICENCE-OGL.md).
Scope: England, Wales and Northern Ireland. Scottish income tax bands differ and are not included. Standard personal allowance only: it is reduced by £1 for every £2 of income over £100,000. Employee and employer Class 1 National Insurance only.

| Column | Type | Example | Description |
|---|---|---|---|
| tax_year | text | 2025-26 | UK tax year, 6 April to 5 April. Never empty. |
| tax | text | income_tax | One of `income_tax`, `ni_class1_employee`, `ni_class1_employer`. |
| band | text | basic_rate | Name of the band or threshold range. |
| rate_percent | number | 20 | Rate as a percentage of income in the band. 0 for the tax-free band. |
| from_gbp | integer | 12571 | Lowest annual income in pounds the band applies to. |
| to_gbp | integer | 50270 | Highest annual income in pounds the band applies to. Empty when there is no upper limit. |
