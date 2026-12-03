# Trading on clouds: the notebook of the talk

`Trading_on_clouds_Group4.ipynb` is the extended version of our final presentation, *Trading on clouds*
(`../slides/Trading on clouds.pptx`). It is a copy of `../Final_Group4.ipynb`, cut to the talk's story; the full
notebook stays the complete record.

## How it follows the talk

| Talk | Notebook |
|---|---|
| 01 Motivation and the paper | (a), Task #1: the oil week, sources, release dates, surprises, the cloud instrument, Table 1 |
| 02 Paper's result & replication | (a), Task #2: identification (Eq. 1 with γ, clouds as an instrument without a first stage), Tables 2 and 3, Figure 5; Task #3: robustness; Task #4: three periods, every sample of at least three years, why the gap is gone |
| 03 Can we see what funds see? | (b): the Sentinel 2 shadow index of Cushing, levels against weekly changes |
| 04 Trading on clouds | (c): the talk's chain from cloudy week to straddle, the straddle's payoff, the straddle and its checks |
| Conclusion | (d): limitations and the talk's three answers |

## What changed against `Final_Group4.ipynb`

* **Cut, off the talk's story:** Task #3 of the full notebook (Table 5, implied volatility after cloudy days, and
  Table 6, price moves after the first clear day), the rolling five-year samples (the heat map covers them) and the
  chart and scorecard of all 27 coefficients against the paper's. The code that only these used (open-to-open returns,
  one plotting helper) is gone too. Tasks #4 and #5 became #3 and #4.
* **Added from the talk:** the identification section, the oil-week motivation, "Why is the gap gone?" (four
  explanations), the straddle's payoff chart, the conclusion as the talk's three questions, and the references
  Katona et al. (2022) and McLean and Pontiff (2016).
* **Sharpened:** the cloudy window cites the paper's footnote 11 (Thursday to Tuesday); the heat-map comments say
  that 153 tests give some significant samples by chance; part (b) states the talk's numbers (1,233 images, 67 dates,
  correlation −0.20 for changes); limitations add the look-ahead in the straddle's cloudy cutoff.
* **Release times fixed (3 December 2026):** off Wednesday (holiday weeks) EIA publishes at 11:00, not 10:30, and the
  paper moves its price windows with the report (Section 4.2). The full notebook measured every report from 10:30, so
  the main window missed 38 of the 261 reports of 2014–18. Part (a) now moves every window 30 minutes later for these
  reports (`report_returns`), with a check of the release time in USO's moves (1.2) and a robustness row with
  Wednesday reports only (Task #3). Effect in 2014–18: main-window gap −0.36 (p = 0.03; before −0.16, p = 0.25; paper
  −0.46), widest window −0.41 (before −0.42), and the "hour-long delay" disappears. But Wednesday reports alone are
  not significant, and the 2007–11 placebo turns positive in the half hour (+0.35, p = 0.02). The full notebook is
  not fixed yet.
* **Unchanged:** every code cell of parts (b) and (c) and their outputs (from the full notebook's run), apart from
  the new payoff chart; part (c) notes which of its half-hour checks the fix touches.
* **Figures:** the updated slide figures of part (a) are in `figures/`. A run writes figures only with
  `SAVE_FIGURES = True`, and then to `../slides/figures/`, the deck's figures.

## Run

Jupyter runs a notebook in its own folder; the first cell switches to `project/`, so it reads the same data as the
full notebook. Setup, licensed data (USO minute bars, OptionMetrics) and the Sentinel 2 cache: see `../README.md`.
