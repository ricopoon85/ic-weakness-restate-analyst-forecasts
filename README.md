# Internal control weaknesses, restatements, and analyst forecasts

This study examines whether internal-control material weaknesses and financial restatements are associated with earnings management and analyst forecast difficulty among U.S. public firms from fiscal years 2010–2025.

## Research questions

1. Do firms with material weaknesses or financial restatements have higher signed or absolute discretionary accruals?
2. Are material weaknesses and restatements associated with greater analyst forecast error or dispersion?

## Methods and findings

The analysis links Compustat financial statements, Audit Analytics internal-control and restatement records, I/B/E/S analyst forecasts, and CRSP monthly stock data. Using FY 2009 for lagged values, the sample includes 80,154 firm-years with discretionary accruals, 50,698 with forecast error, and 45,375 with forecast dispersion. Discretionary accruals are estimated using the Modified Jones model. Forecast error and dispersion are analyzed with OLS models, firm-clustered standard errors, industry and year fixed effects, and firm fixed effects; continuous outcomes are winsorized at the 1st and 99th percentiles.

Material weaknesses are associated with larger absolute discretionary accruals, optimistic analyst forecasts, and greater forecast dispersion, including in models with firm fixed effects. Restatements have no significant standalone association with signed or absolute discretionary accruals, but remain positively associated with forecast optimism; their association with forecast dispersion is no longer significant with firm fixed effects. The interaction results suggest mostly additive rather than compounding associations. These are observational results and do not establish causality.

## Files

- [`Final-Project.pdf`](Final-Project.pdf): Full written report.
- [`Final_Project.Rmd`](Final_Project.Rmd): Full report source.
- [`index.html`](index.html): HTML poster and GitHub Pages landing page.
- [`index.Rmd`](index.Rmd): Poster source.

## Data and reproduction

The analysis uses licensed or subscription-based datasets accessed through WRDS: Compustat, Audit Analytics, I/B/E/S, and CRSP. The datasets themselves are not included in this repository. Reproducing the analysis requires authorized access to those sources, a configured WRDS connection, and the R packages referenced in the report source.
