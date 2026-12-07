# Internal Control Weaknesses, Restatements, and Analyst Forecasts

ACCT3112 final project examining whether internal-control material weaknesses and financial restatements are associated with earnings management and analyst forecast difficulty among U.S. public firms from fiscal years 2010–2025.

## Research questions

1. Do firms with material weaknesses or financial restatements have higher signed or absolute discretionary accruals?
2. Are material weaknesses and restatements associated with greater analyst forecast error or dispersion?

## Methods and findings

The analysis links Compustat financial statements, Audit Analytics internal-control and restatement records, I/B/E/S analyst forecasts, and CRSP monthly stock data. It estimates discretionary accruals using the Modified Jones model and evaluates forecast error and forecast dispersion with firm- and year-level fixed-effects regressions, firm-clustered standard errors, and winsorized continuous outcomes.

Material weaknesses are associated with larger absolute accruals, forecast optimism, and greater analyst disagreement. Restatements show no consistent standalone association with discretionary accruals, but are associated with forecast optimism. The results are observational associations, not causal estimates.

## Files

- [`index.html`](index.html): HTML poster and GitHub Pages landing page.
- [`Final-Project.pdf`](Final-Project.pdf): full written report.
- [`Final_Project.Rmd`](Final_Project.Rmd): full report source.
- [`Poster.Rmd`](Poster.Rmd): poster source.

## Data and reproduction

The analysis uses licensed or subscription-based datasets accessed through WRDS: Compustat, Audit Analytics, I/B/E/S, and CRSP. The datasets themselves are not included in this repository. Reproducing the analysis requires authorized access to those sources, a configured WRDS connection, and the R packages referenced in the source. Do not upload licensed data or credentials.
