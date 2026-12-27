# Changelog

<div align="justify">

Release history for [RIpart Shiny](https://github.com/labrgrupo/RIpart_shiny), the local R/Shiny application for proposing partitions for laboratory reference intervals by age, sex and an optional categorical variable.

## 4.6.17

### Local edition

- Updated the partition CSVs in `Outputs/Partition_data` to include all original results that match each numbered group, including results flagged by the P0.3 and P99.7 outlier screen. The screen still applies when identifying partitions, and the sample sizes in Table 2 describe the results used in that analysis.
- Fixed duplicate underscores in partition filenames when the measurand name ends in a symbol. For example, `PCT_%` now produces `RIpart_PCT_Group_01.csv`.

### Web edition (Posit Connect)

- Keeps the generated HTML report in memory for the session and offers it as a browser download once the analysis finishes. The report includes the same tables and embedded figures.
- Updated the progress message to **Generating the HTML report** to reflect the web workflow.

## 4.6.16

- Aligned **Save Configuration**, **Clear Configuration** and **Generate Report** side by side under **Main Commands** in the local edition. The web edition aligns **Clear Configuration** and **Generate Report** in the same way.
- Increased the spacing between the buttons and **Note 16** in both editions. The buttons wrap automatically on narrow screens.

## 4.6.15

- Added `Outputs/Partition_data`. RIpart saves one CSV file for each numbered group in **Table 2**, using the same group numbers in the filenames (for example, `RIpart_RBC_Group_01.csv`). Each file retains all original columns in their original order, including any identifiers.
- Tracked source rows through group selection, data validation and outlier removal. Each CSV contains the retained results on their original scale, in source order. A result shared by overlapping groups appears once in each applicable file.
- Added checks that the group numbers and row counts match Table 2 before replacing the previous RIpart exports. The completion dialog reports how many partition files were saved.
- Updated delimited file import to preserve single-letter sex codes such as `F`, leading zeros in identifiers and long numeric identifiers that would lose precision.

## 4.6.14

- Replaced the `rpart.plot` rendering of **Figure 1** with a custom tree that shows every proposed group in Table 2. Each terminal node identifies the group and, where applicable, its categories. The tree displays means, counts and percentages and highlights overlapping groups in amber.
- Made the tree height adapt to the number of nodes and the length of their labels. The full tree remains in one continuous figure, including when categories overlap or the partition contains more than 30 groups.
- Embedded the tree as scalable vector graphics (SVG) in Shiny and the standalone HTML report. The local export uses a 600 dpi PNG or a single SVG when the raster image would exceed 16,000 pixels in height.
- Kept `rpart` as one of the four statistical methods used to assess partitioning.

## 4.6.13

- Added **Is the measurand name the same as the column name?** Selecting **Yes** uses the result column name. Selecting **No** opens a required field for the name to display in figures, tables and the HTML report.
- Added optional **Data Source**, **Unit of Measurement** and **Sample Type** fields to the configuration and report. Users can resize the data source field vertically. Figures display the unit in parentheses after the measurand name, for example, **ALT (U/L)**.
- Added explanatory notes for configuration fields in English and Portuguese. Changing the result column resets the measurand name and clears the measurement unit.
- Included the new fields in saved settings and protected the result column from name collisions in the data and outlier exports.

## 4.6.12

- Revised category grouping to allow overlapping proposals. When at least one pair requires separation, RIpart uses the Bron–Kerbosch algorithm to identify maximal sets of compatible categories within that age and sex group. Every pair within a set must have an estimable effect and a **Do not separate** decision. Categories with a **Separate** decision remain in different groups.
- Removed **Allocation pending**. Table 2 now shows the proposed combinations and recalculates the sample size, median, P10, P90 and robust standard deviation for each group.
- Added a note identifying shared results and directing readers to the category density plots. Each shared result contributes to every applicable group and counts once in the overall total.
- Kept missing categories and categories without an estimable comparison in unnumbered rows when the corresponding age and sex group is split by category.

## 4.6.11

- Updated **Table 2** in **Proposed partition** to combine age, sex and category recommendations. Confirmed and relevant pairwise separations now contribute to the proposal even when other pairs in the same age and sex group remain together. The age, sex and categorical data tabs retain the detailed evidence.
- Introduced **Allocation pending** for categories that could not be assigned to a single group from the pairwise decisions. Version 4.6.12 replaced this label with overlapping groups.
- Removed the 30-group limit on the consolidated proposal. The report accommodates observed combinations of up to **30 categories, 100 age bands and two sexes**. Added pagination to long tables in Shiny and the HTML report while retaining all rows in CSV exports.
- Expanded **About RIpart** in English and Portuguese to describe the multimethod approach, the supported combinations and the tables and figures used to present the results.

## 4.6.10

- Renamed the example-data button to **Load livertests example dataset (reflimR package)** and updated the Portuguese label.
- Removed the simulated-data option. Note 2 now describes the bundled `livertests` dataset and its 612 records.

### Mobile layout

- Configuration columns stack on narrow screens, and wide tables scroll horizontally. At phone widths, some plot legends may be clipped, and the sex-specific panels remain side by side.

## 4.6.9

- Defined the **permissible bias ratio (BRp)** at its first mention in **Statistical methods**, in English and Portuguese. BRp is the minimum Robust Bias Ratio required for a difference between groups to be considered relevant.
- Clarified that dynamic programming first finds the lowest-cost eligible segmentation for each candidate number of cuts and then checks the BRp criterion for each pair of adjacent segments.

## 4.6.8

- Made legends reflect the elements drawn in each figure. For example, **Pooled age cut** and **Candidate not retained** appear independently when their corresponding lines are drawn. The same rules apply in Shiny, the HTML report and exported PNGs.
- Updated the Robust Bias Ratio figure notes to describe proposed separations and bootstrap confidence intervals when they are shown.

## 4.6.7

- Moved the bilingual explanation of outlier removal to **About RIpart**. The **Removed outliers** tab presents the summary table and plot in Shiny and the HTML report.

## 4.6.6

- Limited analysis alerts to unmet requirements that prevent the analysis, a step or a comparison from running. Routine outcomes, such as an automatically selected model or a rejected cut, are documented in the results tabs.

## 4.6.5

- Added alerts during and after analysis to identify unmet requirements. Where applicable, messages show the required minimum, the observed count and the affected step.

## 4.6.4

- Added the **Removed (%)** column and a **Total** row to the outlier summary. Each percentage uses the number of valid results before filtering in that row. The total percentage uses all valid results before filtering.

## 4.6.3

- Standardized the base legend size across figures.

## 4.6.2

- Increased the legend size in the outlier plot.

## 4.6.1

- Changed the outlier limits from **P0.5 and P99.5** to **P0.3 and P99.7**, and updated the table, plot and CSV export accordingly.

## 4.6.0

### Changed

- Fit outlier limits separately by sex when sex is mapped. Otherwise, the selected data are fitted together.
- Enabled linear quantile regression with at least **500 valid results and two distinct ages**. With at least **1,000 valid results and four distinct ages**, RIpart first attempts a natural cubic spline and falls back to linear quantile regression if the spline fit is invalid.

### Added

- Added the **Removed outliers** tab to Shiny and the HTML report. It includes a summary by sex and final age band and a plot of the fitted limits and excluded results.
- Added the `Outliers_removed.csv` export with one row per excluded result and its original row number.

## 4.5.5

- Removed the automatic-save path and the list of generated files from the results view.

## 4.5.4

- Moved the warning for a retained cut with borderline support into the **Analysis outcome** row of Table 1.

## 4.5.3

- Expanded the English and Portuguese definitions for the Robust Bias Ratio formulas, including absolute distance from the median and median absolute deviation (MAD).
- Restored the script's earlier documentation structure, including numbered sections and section separators.

## 4.5.2

- Simplified the manual save confirmation to **Settings saved successfully**.

## 4.5.1

- Fixed age partitioning for datasets with a single sex or group level. The app accepts a single mapped sex and evaluates age partitioning within that group.

## 4.5.0

- Replaced the Tukey outlier filter with age-dependent quantile regression using a natural cubic spline and limits at **P0.5 and P99.5**. Filtering runs once on the original scale, before transformation and resampling.
- Updated the scatterplots to show all valid results and calculate their displayed P10, P50 and P90 before outlier removal.

## 4.4.7

- Removed manual detector selection and made all four detection methods standard. Consensus requires support from at least two of the four methods.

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

</div>
