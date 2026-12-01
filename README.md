# Outsourced work in the UK

Analysis code for the Joseph Rowntree Foundation (JRF) report *Outsourced work in the UK*, produced by Just Knowledge. The repository covers two studies:

| Study | What it is |
|------------------------------------|------------------------------------|
| 1\. Nationally representative survey | Estimates the size and demographic make-up of the outsourced workforce, using an Opinium survey of roughly 10,000 UK workers |
| 2\. Experiential survey | Explores outsourced workers' experiences of pay, rights, treatment at work, and the pros and cons of outsourcing |

## Repository contents

```         
data_cleaning.qmd             Study 1: cleans the survey data
methodology.qmd               Study 1: methodology document (weighting, sample, bootstrapped estimates)
Final_report_analysis.Rmd     Study 1 (and Study 2 figures): main analysis, in the order of the report
ReportQA.Rmd                  QA version of the analysis, for checking figures quoted in the report
jrf_nat_rep.Rproj             RStudio project file
Experiential/scripts/         Study 2 cleaning and analysis scripts
```

Respondent-level survey data is **not** included in the repository (see [Data](#data)).

## Getting started

1.  Clone the repository and open `jrf_nat_rep.Rproj` in RStudio, so that `here::here()` resolves to the project root.
2.  Install [R](https://www.r-project.org/) (4.0 or later) and [Quarto](https://quarto.org/).
3.  Obtain the survey data and place it as described under [Data](#data).
4.  Install the R packages the scripts load. `Final_report_analysis.Rmd` installs its own packages from the list in its first chunk. The main ones are `tidyverse`, `haven`, `survey`, `svyVGAM`, `poLCA`, `Hmisc`, `emmeans`, `future.apply`, `flextable`, `wesanderson` and `readxl`.

## Running the analysis

Run the files in this order.

### Study 1: nationally representative survey

1.  **`data_cleaning.qmd`** reads the two Opinium `.sav` deliveries, checks that the second (which adds occupation and sector) can be used in place of the first, and then:

    - applies labels to coded variables
    - calculates pay metrics over different periods (hourly, weekly, annual)
    - classifies respondents as low income or not, against regional medians from the ONS [Annual Survey of Hours and Earnings (ASHE) 2023](https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/earningsandworkinghours/datasets/earningsandhoursworkedukregionbyagegroup)
    - removes income outliers
    - applies alternative groupings to ethnicity and country of birth
    - classifies respondents as outsourced or not

    The script downloads the ASHE tables automatically into the project root on first run (and re-uses them afterwards). At the end, the code that saves the cleaned data (`Cleaned_Data.rds` and `.csv`, dated with the day it is run) is commented out; uncomment it to write a new file.

2.  **`methodology.qmd`** reads the cleaned data and produces the methodology document: sample composition compared with population benchmarks, weighting, and bootstrapped estimates. It renders to HTML and Word. Bootstrap samples are generated the first time and saved to `Data/` as `bootstrap1_1000_3.rds` and `bootstrap2_1000_3.rds`, then re-used after that.

3.  **`Final_report_analysis.Rmd`** is the main analysis, set out in the order of the report (executive summary onwards). It expects the cleaned Study 1 data to be loaded as `data`, and it reads the saved bootstrap file `bootstrap1_1000_3.rds` from the **project root**. If it is not found, it is regenerated. To re-use the file created by `methodology.qmd`, copy it from `Data/` to the project root.

4.  **`ReportQA.Rmd`** repeats the analysis for checking the figures quoted in the report.

> **Dated filenames.** Scripts read a specific dated cleaned file (for example `methodology.qmd` reads `2025-06-23 - Cleaned_Data.rds`). If you save a new cleaned file, update the filename in the scripts that read it.

### Study 2: experiential survey

The scripts are in `Experiential/scripts/`. Run them in this order:

1.  **`data_cleaning.R`** cleans the experiential survey data and calculates pay metrics. Like the Study 1 script, it downloads the ASHE tables into the project root on first run.
2.  Then any of the analysis scripts:
    - `JRF Experiential Survey.qmd`: main descriptive analysis
    - `Crosstabulations.qmd` and `Updated x tabs for MB 25_01_21.qmd`: cross-tabulations
    - `pros-and-cons-analysis.qmd`: the pros and cons of outsourcing
    - `Report Findings.qmd`: figures reported in the findings
    - `Linear Modelling.R`: regression models

Rendered `.html` versions of three of the Quarto documents are included. To render from the command line:

```         
quarto render path/to/file.qmd
```

In RStudio you can also knit with Ctrl+Shift+K.

## Data

The survey data is not stored in this repository.

The scripts expect the following files:

| File | Used by | Description |
|------------------------|------------------------|------------------------|
| `UK23626 Workers sample data with nat rep and graduates weight.sav` | `data_cleaning.qmd` | First Opinium delivery (Study 1) |
| `JRF Outsourced Workers - Occupations and Sectors.sav` | `data_cleaning.qmd` | Second Opinium delivery, adds occupation and sector (Study 1) |
| `<date> - Cleaned_Data.rds` / `.csv` | `methodology.qmd` | Output of `data_cleaning.qmd`. `Final_report_analysis.Rmd` and `ReportQA.Rmd` use the same data, loaded as `data` |
| `UK23626 - JRF - Outsourced workers - Experiential data excluding firm names.sav` | `Experiential/scripts/data_cleaning.R` | Experiential survey data (Study 2) |
| `<date> - clean_data_jrf_experiential.csv` / `.rds` | `methodology.qmd`, `Crosstabulations.qmd`, `Updated x tabs for MB 25_01_21.qmd`, `pros-and-cons-analysis.qmd`, `Report Findings.qmd`, `Linear Modelling.R` | Output of `Experiential/scripts/data_cleaning.R` |
| `postx2_data.csv` | `JRF Experiential Survey.qmd` | Experiential survey data used by the main descriptive analysis (Study 2) |
| `bootstrap1_1000_3.rds`, `bootstrap2_1000_3.rds` | `methodology.qmd`, `Final_report_analysis.Rmd` | Saved bootstrap samples, regenerated if absent (see above for where each script looks) |

Place the files in the folders the scripts read from. Scripts use a mix of paths: the Study 1 scripts read from the folder they are run in or from `../Data/`, while the Study 2 scripts read from `data/`, `../data/` or `./Experiential/data/` depending on the script. Check the first data-loading line of each script and adjust it to your folder layout.

Summary tables and figures are written to an `outputs/` folder at the project root. Create it (with `data/`, `figures/` and `methodology/data/` subfolders) before running the scripts if it does not exist.

## Citation

Bestwick, M. and Bokhari, T. (2026) *Outsourced work in the UK*. York: Joseph Rowntree Foundation.

## Licence

Code licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en). See the individual licences for any other data sets used in this analysis before using or reproducing them.

## Contact

Just Knowledge: [hello\@justknowledge.org.uk](mailto:hello@justknowledge.org.uk){.email}
