<img src="./RIpart_logo.png" width="200" alt="RIpart logo" />

# RIpart Shiny — Local edition

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-0078B4?style=flat)](./LICENSE.txt)
[![Last commit](https://img.shields.io/github/last-commit/labrgrupo/RIpart_shiny/main?style=flat&label=last%20commit&color=2ea44f)](https://github.com/labrgrupo/RIpart_shiny/commits/main/)
[![Version: 4.6.16](https://img.shields.io/badge/version-4.6.16-0078B4?style=flat)](https://github.com/labrgrupo/RIpart_shiny/releases/tag/v4.6.16)

<div align="justify">

This is the **local edition of RIpart for RStudio Desktop**. Run `app.R` on your computer to inspect the results in Shiny and save the HTML report, tables, figures, and analysis settings locally. For browser-based use, open the [hosted edition on Posit Connect Cloud](https://labrgroup-ripart.share.connect.posit.cloud/).

RIpart proposes groups for separate laboratory reference interval (RI) estimation. It evaluates **age**, **sex or another two-level grouping variable**, and **one optional categorical variable**, such as measurement procedure, analyzer model, manufacturer, or laboratory site. Estimate the RIs for the proposed groups and assess whether their reference limits differ enough to justify separate intervals.

[Quick start](#quick-start) · [Run an analysis](#run-an-analysis) · [Local outputs](#local-outputs) · [Analytical workflow](#analytical-workflow) · [How to cite RIpart](#how-to-cite-ripart)

## Quick start

Install [R](https://cran.r-project.org/) and [RStudio Desktop](https://docs.posit.co/ide/user/download.html).

1. Open the [RIpart Shiny v4.6.16 release on GitHub](https://github.com/labrgrupo/RIpart_shiny/releases/tag/v4.6.16). Download the source code ZIP, extract it, and open the folder containing `app.R`. Make sure you can write files in that folder.
2. Install the application packages from the R console.

   ```r
   install.packages(c("shiny", "callr", "shinyjs", "shinythemes", "kableExtra",
                      "readxl", "rmarkdown", "rpart", "base64enc",
                      "htmltools", "quantreg"))
   ```

3. Open `app.R` in RStudio, click **Run App**, and keep the R session running while using RIpart.

## Run an analysis

1. In **Configuration**, upload a `.csv`, `.txt`, `.xls`, or `.xlsx` file with one row per result, or select **Load livertests example dataset (reflimR package)**. The embedded dataset contains 612 records with age, sex, group, and results for eight analytes.
2. Select the result column and choose whether to use its name or enter a custom measurand name. You can also enter the data source, unit of measurement, and sample type. Select the age column and age unit. Select sex or another grouping variable if applicable. Comparison within age bands uses two groups. Data from a single sex or group can still be analyzed for age partitioning.
3. To compare categories, select a separate column under **Categorical column (optional)**. For example, select an analyzer-model column to compare results across models. You can set a short label for plots and choose whether to include qualifying category splits in the proposed partition and decision tree.
4. Review the minimum group size, the permissible bias ratio (BRp), and the transformation setting. With the default minimum of **120 results per group**, the analysis requires **360 valid results** after applying the selected data and group settings.
5. Click **Generate Report**. On completion, review **Proposed partition** or click **Download HTML report**.

| Tab | Contents |
| --- | --- |
| **Proposed partition** | Table 2 lists the proposed groups and their descriptive statistics. Figure 1 shows the same numbered groups in a single tree and highlights overlapping groups in amber. |
| **Age: consensus between methods** | Candidate age thresholds, support by method, and decisions for pooled data and eligible subgroups. |
| **Sex: consensus between methods** | Evidence for separating the two groups within each age band. |
| **Categorical data** | Pairwise comparisons, recommendations within the resulting partitions, descriptive statistics, and kernel density plots where available. |
| **Removed outliers** | Counts and percentages of excluded results by sex and final age band, plus a plot of fitted limits where available. |
| **About RIpart** | Methods, decision criteria, formulas, and references. |

<details>
<summary>View an example of the RIpart Shiny interface</summary>

![Example of the RIpart Shiny interface showing dataset selection and analysis settings](./Interface_Shiny.png)

</details>

## Local outputs

A successful export replaces the files from the previous RIpart run in the app's `Outputs/` folder.

| Folder or file | Contents |
| --- | --- |
| `Outputs/Figures/` | PNG figures at 600 dpi. Very tall partition trees are saved as a single SVG file. |
| `Outputs/Partition_data/` | One CSV per numbered group in Table 2 (e.g., `RIpart_RBC_Group_01.csv`). Each file retains all original columns, including any identifiers, and preserves the original row order. Shared results appear once in each applicable file. |
| `Outputs/Spreadsheets/` | Numbered CSV tables, `*_Data_used.csv` with the retained records, and `*_Outliers_removed.csv` with the excluded records. |
| `Outputs/Report_HTML/` | Standalone HTML report with embedded tables and figures and a **Configuration** tab documenting the settings used. |
| `Outputs/saved_params.Rds` | Input selections and analysis settings. |

The outlier CSV records the source row, age, result, fitted limits, and reason for exclusion. **Save Configuration** saves the current selections before the first run and re-exports the latest analysis after a run. Click **Generate Report** to apply changes to the inputs or settings.

## Analytical workflow

### Data preparation and outlier assessment

RIpart fits age-dependent **P0.3 and P99.7** limits using `quantreg` on the original result scale before transformation and subsampling. The limits are fitted separately by mapped sex, or jointly when sex is unmapped. Results strictly outside the fitted limits are excluded from partitioning. The main scatterplots and their displayed P10, P50, and P90 use all valid results before outlier exclusion.

| Data available for each fit | Model |
| --- | --- |
| Fewer than 500 valid results or fewer than two distinct ages | The analysis retains all valid records for that group. |
| At least 500 valid results and two distinct ages | RIpart fits linear quantile regression unless the spline criteria are met. |
| At least 1,000 valid results and four distinct ages | RIpart first fits a natural cubic spline with three degrees of freedom. If the spline fit is invalid, it tries a linear fit. |

If no valid limits can be fitted, the analysis retains the group's valid records. After filtering, automatic transformation uses the natural logarithm if all retained results are positive and the absolute Bowley skewness decreases by at least 0.05.

### Order of partitioning

1. **Age.** RIpart searches for age thresholds across all analyzed results.
2. **Sex or another two-level grouping variable.** RIpart compares the two groups within each pooled age band when both meet the minimum sample size. Adjacent bands that support separation are joined into a region. Within each region, age thresholds are reassessed separately for each group with at least twice the minimum sample size.
3. **Optional categorical variable.** RIpart compares up to 30 categories in pairs within each age and sex group. Each category in a comparison must meet the minimum sample size. When **Include category in the proposed partition and decision tree** is enabled, Table 2 and Figure 1 reflect the pairwise decisions. If no pair requires separation, the categories remain pooled. Otherwise, RIpart groups categories together only when each pair in the group has an estimable effect and a **Do not separate** decision. A category can belong to more than one group. Each shared result counts once in the overall total.

### Statistical methods

| Method | Age analysis | Two-group comparisons |
| --- | --- | --- |
| Regression tree (CART, `rpart`) | Searches for age thresholds that reduce the sum of squared deviations from group means. | Supports separation when the fitted tree splits by group. |
| Robust percentile profile | Uses dynamic programming to segment the P10, P50, and P90 profiles across age blocks. For each candidate number of cuts, it finds the lowest-cost solution that meets the minimum group size. It retains the largest number of cuts for which all adjacent comparisons meet BRp. | Compares the three percentiles directly and supports separation when the Robust Bias Ratio reaches BRp. |
| Changes in mean and variance | Uses binary segmentation with a Gaussian likelihood to detect changes in mean and variance. | Compares a common mean and variance with group-specific means and variances. |
| Changes in tail proportions | Uses binary segmentation with a multinomial likelihood to detect changes in the proportions below pooled P10, at or between pooled P10 and P90, and above pooled P90. | Compares the proportions in these same three ranges between groups. |

Both likelihood methods require an improvement exceeding a BIC-type penalty of `3 × log(n)`, where `n` is the sample size for that method run. The pooled P10 and P90 used to define the tail ranges are calculated from the prepared dataset and held fixed across subsamples.

### Consensus and relevance

Within each analysis, the **four methods** use the same random subsamples drawn without replacement. Each subsample uses half the available results, rounded down and capped at 50,000. RIpart divides 1,300,000 by the pooled age subsample size and rounds down to set the number of subsamples. Categorical comparisons share a sampling budget. A division reaches consensus when **at least two methods** support it in **at least 60% of subsamples each**. For age thresholds, support is matched within **±1 unit of the selected age scale**.

A division can be retained when it reaches consensus, each resulting group meets the configured minimum sample size (**120 by default**), and the **Robust Bias Ratio** reaches the selected relevance threshold (**BRp = 0.375 by default**, with 0.250 and 0.125 also available). The ratio is the largest absolute difference between matching P10, P50, or P90 values divided by the pooled within-group robust standard deviation. RIpart calculates the effect from all prepared observations in the comparison on the analysis scale. It pools the MAD-based group standard deviations by taking the square root of the sample-size-weighted mean of their squares. RIpart uses the BRp settings as exploratory thresholds for partitioning. The multipliers come from the analytical-bias specifications described by [Fraser et al. (1997)](https://doi.org/10.1177/000456329703400103).

For sex and category pairs, the tables show the Robust Bias Ratio and its **95% bootstrap confidence interval** when estimable. The point estimate is used for the separation decision. See **About RIpart** for the formulas and details of the subsampling rules.

## How to cite RIpart

If you use RIpart in published work, cite the software and report the version used.

> Dias, A. C. *RIpart Shiny — Reference Interval Partitioning* (version 4.6.16) [R Shiny software]. Grupo Lab R. [https://github.com/labrgrupo/RIpart_shiny/releases/tag/v4.6.16](https://github.com/labrgrupo/RIpart_shiny/releases/tag/v4.6.16)

## Version history

[View release v4.6.16 on GitHub](https://github.com/labrgrupo/RIpart_shiny/releases/tag/v4.6.16) or see the [changelog](./CHANGELOG.md) for changes by version.

## Documentation and support

- Use the embedded `livertests` dataset to explore the application. The **About RIpart** tab describes the methods and lists their references.
- Report reproducible problems through [GitHub Issues](https://github.com/labrgrupo/RIpart_shiny/issues). Include the RIpart version, R version, operating system, and error message. Contact [Alan Carvalho Dias](mailto:alancdias@hotmail.com) or [Grupo Lab R](mailto:labrgrupo@gmail.com).

## License

Developed by Alan Carvalho Dias and Grupo Lab R. Distributed under the [GPL-3.0 license](./LICENSE.txt).

</div>
