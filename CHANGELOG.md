# Changelog

Release history for [RIpart Shiny](https://github.com/labrgrupo/RIpart_shiny), the local R/Shiny application for proposing age and sex partitions for laboratory reference intervals.

## 4.3.0

### Added

- Added **Partitioning criterion and relevance** to **About RIpart** in the app and in the standalone HTML report. The section shows the standardized difference criterion based on P10, P50 and P90, the formula for the pooled robust standard deviation, and definitions of all variables.
- Documented the source of the exploratory BRp multipliers and linked to Fraser et al. (1997) via DOI. The documentation explains that the calculation uses the analysis scale, including the logarithmic scale when selected.
- Added the actual number of subsamples, the number of results per pooled age subsample, and the total number of results processed across pooled age subsamples to the report's **Configuration** table.

### Changed

- Replaced the free-entry relevance threshold with a **Permissible bias ratio (BRp)** dropdown. The options are **0.375**, **0.250** and **0.125**, with **0.375** selected by default. The selected value is passed as a numeric threshold to the analysis and saved settings. Configuration and calculation tables now identify it as BRp.
- Set the age grid to one unit and the resampling support window to **±1 unit**, using years, months or days as selected for the input column. The age grid no longer expands its step to fit a maximum of 250 positions. The linked rule for excluding nearby candidates now uses a distance of three age units.
- Replaced the manual resampling count with an automatic calculation after preprocessing. For (n) usable results, the pooled age subsample size is `m = min(floor(n / 2), 50000)` and the number of subsamples is `B = floor(1300000 / m)`. The pooled age analysis therefore processes up to **1.3 million result instances across its subsamples**. Sex comparisons and within-group age analyses use the same repeat count with their own eligible results.
- Updated the borderline-support message to direct users to assess the impact on reference limits. Removed the manual resampling setting from the app and saved configuration.
- Reorganised the **About RIpart** bibliography alphabetically. The updated list contains **14 references** with clickable DOI links that open in a new tab.

### Performance

- Reworked dynamic programming for robust percentile profile segmentation to calculate one column of segment costs at a time. This removes the need to allocate the full square matrix of segment costs.
- Reduced repeated copying during resampling by storing detected age thresholds by run and combining them once for each method.
- Restricted age-bin aggregation for likelihood calculations to runs in which the mean-and-variance detector or the tail-proportion detector is active.

### Fixed

- Fixed an English report generation error when the report received an already translated age-unit label. The tolerance window now displays the appropriate unit in English and Portuguese.
- Fixed clipping of the partitioning formulas in the RStudio Viewer. Both equations are embedded as responsive images with padding in **About RIpart** and in the standalone HTML report.

## 4.2.10

- Updated the **Configuration** commands in the local edition.
- Added a blue gradient progress indicator and a completion dialog that offers the standalone HTML report for download.

See [GitHub Releases](https://github.com/labrgrupo/RIpart_shiny/releases) for published packages.
