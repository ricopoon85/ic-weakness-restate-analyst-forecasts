# Internal control weaknesses, restatements, and analyst forecasts

This study examines whether internal-control material weaknesses and financial restatements are associated with earnings management and analyst forecast difficulty among US public firms from fiscal years 2010-2025.

## Research questions

1. Do firms with material weaknesses or financial restatements have higher signed or absolute discretionary accruals?
2. Are material weaknesses and restatements associated with greater analyst forecast error or dispersion?

## Data and reproduction

The analysis uses licensed or subscription-based datasets accessed through WRDS: Compustat, Audit Analytics, I/B/E/S, and CRSP. The datasets themselves are not included in this repository. Reproducing the analysis requires authorized access to those sources, a configured WRDS connection, and the R packages referenced in the report source.

## Methods and findings

The analysis links Compustat items, Audit Analytics internal control and restatement records, I/B/E/S analyst forecasts, and CRSP monthly stock data. It estimates discretionary accruals using the Modified Jones model and evaluates forecast error and forecast dispersion with firm- and year-level fixed-effects regressions, firm-clustered standard errors, and winsorized continuous outcomes.

Material weaknesses are associated with larger absolute accruals, forecast optimism, and greater analyst disagreement. Restatements show no consistent standalone association with discretionary accruals, but are associated with forecast optimism. The results are observational associations, not causal estimates.

## Files

- <a href="Final-Project.pdf" target="_blank" rel="noopener noreferrer">Final-Project.pdf</a>: Full written report.
- <a href="Final-Project.Rmd" target="_blank" rel="noopener noreferrer">Final-Project.Rmd</a>: Full report source.
- <a href="index.html" target="_blank" rel="noopener noreferrer">index.html</a>: HTML poster and GitHub Pages landing page.
- <a href="index.Rmd" target="_blank" rel="noopener noreferrer">index.Rmd</a>: Poster source.
