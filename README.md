<img src="RIpart_logo.png" width="200" alt="RIpart logo" />

# RIpart Shiny

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-0078B4?style=flat)](./LICENSE.txt)
[![Last commit](https://img.shields.io/github/last-commit/labrgrupo/RIpart_shiny/main?style=flat&label=last%20commit&color=2ea44f)](https://github.com/labrgrupo/RIpart_shiny/commits/main/)
![Version: 4.2.10](https://img.shields.io/badge/version-4.2.10-0078B4?style=flat)

<div align="justify">

RIpart is an R/Shiny application for proposing age and sex partitions for laboratory reference intervals (RIs). It runs locally in RStudio and saves analytical outputs and HTML reports on your computer.

**[RIpart Shiny repository](https://github.com/labrgrupo/RIpart_shiny)** · [Quick start](#quick-start) · [How to cite RIpart](#how-to-cite-ripart) · [Version history](#version-history)

Use the local edition of `app.R` in a writable folder.

## Quick start

Install [R](https://cran.r-project.org/) first, then [RStudio Desktop](https://docs.posit.co/ide/user/download.html). An internet connection is required to install the R packages.

1. Place the local `app.R` in a writable folder.
2. Open that file in RStudio and install the required packages from the R console.

   ```r
   install.packages(c("shiny", "callr", "shinyjs", "shinythemes", "kableExtra",
                      "readxl", "rmarkdown", "rpart", "rpart.plot", "base64enc"))
   ```

3. Click **Run App** and keep the R session running while you use RIpart.

For subsequent runs, open `app.R` in RStudio and click **Run App**. This edition was tested with R 4.5.0.

## Run an analysis

In **Configuration**, upload a `.csv`, `.txt`, `.xls` or `.xlsx` file, or load a demonstration dataset. Map the result and age columns and, if applicable, the sex or other binary group column. Review the age unit, active methods and analysis settings. Select **Generate Report** to start the analysis. The progress indicator shows the current stage, and the completion dialog offers the HTML download.

<details>
<summary>View the RIpart Shiny interface</summary>

![RIpart Shiny interface showing dataset selection and analysis settings](www/Interface_Shiny.png)

</details>

## Local outputs

| Folder or file | Contents |
| --- | --- |
| `Outputs/Figures/` | PNG figures at 600 DPI |
| `Outputs/Spreadsheets/` | Numbered CSV tables and the records used in the analysis |
| `Outputs/Report_HTML/` | Standalone HTML reports |
| `Outputs/saved_params.Rds` | Saved input selections and analysis settings |

RIpart exports these files when you generate a report. After a completed run, **Save Configuration** writes the current inputs and re-exports the completed analysis. If you change the inputs, select **Generate Report** to keep the exported settings and results aligned. The report’s **Configuration** tab records the settings used for that run.

## Analytical workflow

**Age partitioning.** RIpart combines a regression tree (`rpart`), dynamic programming on robust percentile profiles, and binary segmentation for changes in mean and variance or in tail proportions. A candidate age threshold is evaluated using agreement across methods, support across repeated subsamples, the minimum group size, and a standardized difference based on P10, P50 and P90.

**Sex or group separation.** Within each pooled age band, RIpart compares the two levels using the same consensus and relevance criteria. When separation is retained, age is reassessed within each level. The final proposal is displayed as a numbered table and a decision tree drawn with `rpart.plot`, with empirical P10, P50 and P90 profiles for context. Estimate and validate reference intervals for the proposed groups separately.

## How to cite RIpart

If you use RIpart in published work, cite the software and report the version used.

> Dias, A. C. *RIpart Shiny — Reference Interval Partitioning* (version 4.2.10) [R Shiny software]. Grupo Lab R. [https://github.com/labrgrupo/RIpart_shiny](https://github.com/labrgrupo/RIpart_shiny)

## Version history

**v4.2.10.** The local edition has updated Configuration commands, a blue gradient progress indicator and a completion dialog that flashes the page and offers the HTML download. See [Releases](https://github.com/labrgrupo/RIpart_shiny/releases) for published versions. Record the software version and keep the source data and report to reproduce a run.

## Hosted version, documentation, and support

- Use [RIpart Shiny Connect](https://github.com/labrgrupo/RIpart_shiny_connect) for the browser edition and its deployment instructions.
- Use the built-in demonstration datasets to explore the application. The **About** tab describes the methods and lists their references.
- Report reproducible problems through [GitHub Issues](https://github.com/labrgrupo/RIpart_shiny/issues). Include the RIpart version, R version, operating system and error message. Contact [Alan Carvalho Dias](mailto:alancdias@hotmail.com) or [Grupo Lab R](mailto:labrgrupo@gmail.com).

## License

Developed by Alan Carvalho Dias and Grupo Lab R. Distributed under the [GPL-3.0 license](./LICENSE.txt).

</div>
