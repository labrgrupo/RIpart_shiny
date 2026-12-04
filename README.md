<img src="RIpart_logo.png" width="200" alt="RIpart logo" />

# RIpart Shiny

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-0078B4?style=flat)](./LICENSE.txt)
[![Last commit](https://img.shields.io/github/last-commit/labrgrupo/RIpart_shiny/main?style=flat&label=last%20commit&color=2ea44f)](https://github.com/labrgrupo/RIpart_shiny/commits/main/)
![Version: 4.4.7](https://img.shields.io/badge/version-4.4.7-0078B4?style=flat)

RIpart is an R/Shiny application that identifies candidate groups for separate laboratory reference intervals (RIs). It evaluates partitioning by **age, sex or another two-level grouping variable, and one optional categorical variable selected by the user**. The categorical variable can represent a measurement procedure, analyzer model, manufacturer, laboratory site, or another characteristic recorded in the dataset.

This edition runs locally in RStudio and saves the analysis outputs on your computer. RIpart proposes partitions. Estimate and validate the RIs for the proposed groups separately.

**[RIpart Shiny repository](https://github.com/labrgrupo/RIpart_shiny)** · [Quick start](#quick-start) · [Run an analysis](#run-an-analysis) · [How to cite RIpart](#how-to-cite-ripart) · [Version history](#version-history)

## Quick start

Install [R](https://cran.r-project.org/) and [RStudio Desktop](https://docs.posit.co/ide/user/download.html). An internet connection is required to install the R packages.

1. Place the local `app.R` in a folder where you can write files.
2. Open `app.R` in RStudio and install the required packages from the R console.

   ```r
   install.packages(c("shiny", "callr", "shinyjs", "shinythemes", "kableExtra",
                      "readxl", "rmarkdown", "rpart", "rpart.plot", "base64enc"))
   ```

3. Click **Run App** and keep the R session running while you use RIpart.

For subsequent runs, open `app.R` in RStudio and click **Run App**.

## Run an analysis

1. In **Configuration**, upload a `.csv`, `.txt`, `.xls`, or `.xlsx` file, or load a demonstration dataset.
2. Select the result column for one analyte, the age column, and, if applicable, the sex or other two-level grouping column.
3. To compare a variable with two or more categories, select its column under **Categorical column (optional)**. Use a separate column for this variable. For example, select `MODEL` to compare results from different analyzer models. You can enter a short name for the plots and tree and choose whether to include supported category splits in the proposed partition and decision tree.
4. Review the age unit, active methods, and analysis settings. Click **Generate Report**. The progress dialog shows each stage, and the completion dialog offers a download of the standalone HTML report.

Review the **Proposed partition** tab for the consolidated table and decision tree. In **Categorical data**, review the recommendation for each age and sex group, the evidence for each pair of categories, descriptive statistics, and kernel density plots where available.

<details>
<summary>View the RIpart Shiny interface</summary>

![RIpart Shiny interface showing dataset selection and analysis settings](www/Interface_Shiny.png)

</details>

## Local outputs

| Folder or file | Contents |
| --- | --- |
| `Outputs/Figures/` | PNG figures at 600 DPI |
| `Outputs/Spreadsheets/` | Numbered CSV tables and the records used in the analysis |
| `Outputs/Report_HTML/` | Standalone HTML report |
| `Outputs/saved_params.Rds` | Saved input selections and analysis settings |

Each successful run replaces the previous analysis files in `Outputs`. Before an analysis, **Save Configuration** saves the current selections. After a completed run, it re-exports the results and settings from that run. If you change the inputs and want to apply them, click **Generate Report**. The HTML report's **Configuration** tab records the settings used.

## Analytical workflow

**Age partitioning.** RIpart combines a regression tree (`rpart`), dynamic programming on robust percentile profiles, binary segmentation for changes in mean and variance, and binary segmentation for changes in tail proportions. An age threshold is evaluated using agreement across methods, stability across subsamples, minimum group size, and the Robust Bias Ratio based on differences in P10, P50, and P90.

**Sex or group separation.** Within each pooled age band, RIpart compares the two levels using the consensus and relevance criteria. When separation is supported, age thresholds are reassessed within each level.

**Optional categorical partitioning.** Within each resulting age band and sex or group stratum, RIpart compares eligible categories pairwise. The **Categorical data** tab reports the sample sizes, method support, Robust Bias Ratio with a 95% bootstrap confidence interval, and partitioning decision for each pair. A full split by category is recommended when every observed category meets the minimum sample size, every pairwise effect is estimable, and every pair meets the separation criteria. When only some pairs support separation, RIpart flags them for review. With **Include category in the proposed partition and decision tree** enabled, full category splits are added to the consolidated table and decision tree, subject to the 30-group limit.

## How to cite RIpart

If you use RIpart in published work, cite the software and report the version used.

> Dias, A. C. *RIpart Shiny — Reference Interval Partitioning* (version 4.4.7) [R Shiny software]. Grupo Lab R. [https://github.com/labrgrupo/RIpart_shiny](https://github.com/labrgrupo/RIpart_shiny)

## Version history

**v4.4.7.** The local edition supports pairwise analysis of a user-selected categorical variable, includes supported category splits in the consolidated proposal when enabled, and replaces the files from the previous successful run.

**v4.2.10.** Updated Configuration commands, added a blue gradient progress indicator, and introduced a completion dialog with a standalone HTML download.

## Hosted version, documentation, and support

- Use [RIpart Shiny Connect](https://github.com/labrgrupo/RIpart_shiny_connect) for the hosted edition and its deployment instructions.
- Use the built-in demonstration datasets to explore the application. The **About RIpart** tab describes the methods and lists their references.
- Report reproducible problems through [GitHub Issues](https://github.com/labrgrupo/RIpart_shiny/issues). Include the RIpart version, R version, operating system, and error message. Contact [Alan Carvalho Dias](mailto:alancdias@hotmail.com) or [Grupo Lab R](mailto:labrgrupo@gmail.com).

## License

Developed by Alan Carvalho Dias and Grupo Lab R. Distributed under the [GPL-3.0 license](./LICENSE.txt).
