---
output: 
  html_document: 
---

---
title: "SDC-Report"
---





## Input Data
The data set consists of **24** observations



## Information on selected important (key) variables
- **Categorical key variable(s)**: *UTILNAME* | *STATE*
- **Continuous key variable(s)**: *RESSALES* | *COMSALES* | *INDSALES*
- **Weight variable**: *not defined*
- **householdID**: *not defined*
- **strataVariable(s)**: *not defined*

## Modifications
- Modifications on categorical key variables: **TRUE**
- Modifications on continuous key variables: **TRUE**
- Modifications using PRAM: **FALSE**
- Local suppressions: **FALSE**


## Disclosure risk:




### Frequency Analysis for Categorical Key Variables
#### Number of observations violating
- **2-Anonymity:** 0 (original dataset: 0)
- **3-Anonymity:** 0 (original dataset: 0)


#### Percentage of observations violating
- **2-Anonymity:** 0.000% (original dataset: 0.000%)
- **3-Anonymity:** 0.000% (original dataset: 0.000%)

###  Disclosure Risk for Categorical Variables
Expected Percentage of Reidentifications:

- **modified data**: 4.167% (~ 1.000 observations)
- **original data**: 4.167% (~ 1.000 observations)


#### 10 combinations of categories with highest risks


|UTILNAME    |STATE |risk  | fk| Fk|
|:-----------|:-----|:-----|--:|--:|
|EIA Utility |US    |0.042 | 24| 24|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|
|NA          |NA    |NA    | NA| NA|


### Disclosure Risk Continuous Scaled Variables
The (distance-based) disclosure risk for continous key variables is between 0.000% and 4.167% in the modified data.

In the original data, the risk is assumed to be approximately 100.000%.




## Data Utility
### Frequencies Categorical Key Variables:
#### Variable: *UTILNAME*


|Categories  | Original data| Modified data|
|:-----------|-------------:|-------------:|
|EIA Utility |            24|            24|

#### Variable: *STATE*


|Categories | Original data| Modified data|
|:----------|-------------:|-------------:|
|US         |            24|            24|



### Data Utility of Continuous Scaled Key Variables
#### Univariate summary of variable *RESSALES*


|        | Original| Modified|    Difference|
|:-------|--------:|--------:|-------------:|
|Min.    | 103157.9| 107080.1| -3922.2400000|
|1st Qu. | 146366.8| 149200.7| -2833.9285000|
|Median  | 167954.3| 168653.5|  -699.1598000|
|Mean    | 167314.1| 167314.1|     0.0025333|
|3rd Qu. | 187835.3| 184958.9|  2876.3696750|
|Max.    | 245520.0| 234834.1| 10685.9448200|


#### Univariate summary of variable *COMSALES*


|        |  Original| Modified|    Difference|
|:-------|---------:|--------:|-------------:|
|Min.    |  85741.49|  89707.4| -3965.9150000|
|1st Qu. | 127405.90| 126719.0|   686.9002500|
|Median  | 136704.14| 138901.3| -2197.1648950|
|Mean    | 134734.77| 134734.8|    -0.0338779|
|3rd Qu. | 145259.81| 143206.5|  2053.3062975|
|Max.    | 184330.54| 178090.8|  6239.7379100|


#### Univariate summary of variable *INDSALES*


|        | Original| Modified|    Difference|
|:-------|--------:|--------:|-------------:|
|Min.    | 48335.86|  50123.2| -1787.3430000|
|1st Qu. | 62579.69|  63055.1|  -475.4101250|
|Median  | 66836.88|  67084.5|  -247.6176100|
|Mean    | 66103.89|  66103.9|    -0.0139725|
|3rd Qu. | 69471.54|  68887.5|   584.0435525|
|Max.    | 84894.58|  83378.1|  1516.4790400|


#### Information Loss Criteria
- **Criteria IL1:** 210.084%
- **Difference of Eigenvalues in modified data:** 103.068% (0.00% in original data)

#### Boxplot of Differences

![plot of chunk unnamed-chunk-15](figure/unnamed-chunk-15-1.png)

## R-Code



## Session-Info
### About the R-Version
- **Version**: R version 4.5.1 (2025-06-13 ucrt)
- **Platform**: x86_64-w64-mingw32

### Locales
*LC_COLLATE=French_France.utf8* | *LC_CTYPE=French_France.utf8* | *LC_MONETARY=French_France.utf8* | *LC_NUMERIC=C* | *LC_TIME=French_France.utf8*

### Attached base packages
*stats* | *graphics* | *grDevices* | *utils* | *datasets* | *methods* | *base*

### Other attached packages
*tidyr (1.3.1)* | *ggplot2 (3.5.2)* | *sdcMicro (5.7.8)* | *dplyr (1.1.4)* | *eia (0.4.2)*

### Packages loaded via Namespace (but not attached)
*generics (0.1.4)* | *prettydoc (0.4.1)* | *shinyBS (0.61.1)* | *robustbase (0.99-4-1)* | *digest (0.6.37)* | *magrittr (2.0.3)* | *rhandsontable (0.3.8)* | *evaluate (1.0.4)* | *grid (4.5.1)* | *RColorBrewer (1.1-3)* | *pbdZMQ (0.3-14)* | *fastmap (1.2.0)* | *jsonlite (2.0.0)* | *promises (1.3.3)* | *httr (1.4.7)* | *purrr (1.0.4)* | *scales (1.4.0)* | *textshaping (1.0.1)* | *cli (3.6.5)* | *shiny (1.10.0)* | *rlang (1.1.6)* | *crayon (1.5.3)* | *litedown (0.7)* | *commonmark (1.9.5)* | *base64enc (0.1-3)* | *withr (3.0.2)* | *repr (1.1.7)* | *cachem (1.1.0)* | *tools (4.5.1)* | *uuid (1.2-1)* | *memoise (2.0.1)* | *DT (0.33)* | *httpuv (1.6.16)* | *curl (6.4.0)* | *IRdisplay (1.1)* | *vctrs (0.6.5)* | *R6 (2.6.1)* | *mime (0.13)* | *lifecycle (1.0.4)* | *htmlwidgets (1.6.4)* | *MASS (7.3-65)* | *ragg (1.4.0)* | *cluster (2.1.8.1)* | *pkgconfig (2.0.3)* | *pillar (1.10.2)* | *later (1.4.2)* | *gtable (0.3.6)* | *data.table (1.17.6)* | *glue (1.8.0)* | *Rcpp (1.0.14)* | *systemfonts (1.2.3)* | *DEoptimR (1.1-3-1)* | *xfun (0.52)* | *tibble (3.3.0)* | *tidyselect (1.2.1)* | *knitr (1.50)* | *IRkernel (1.3.2)* | *farver (2.1.2)* | *xtable (1.8-4)* | *htmltools (0.5.8.1)* | *labeling (0.4.3)* | *rmarkdown (2.29)* | *carData (3.0-5)* | *compiler (4.5.1)* | *markdown (2.0)*

# Disclaimer
**R**-Package [**sdcMicro**](https://cran.r-project.org/web/packages/sdcMicro/) is developed and maintained by Statistics Austria ([**www.statistik.at**](http://www.statistik.at)).

Please use the issue-tracker on *github* to report any issues:

- [**Issue-Tracker for sdcMicro**](https://github.com/sdcTools/sdcMicro/issues)

--------------------------------------
This report was generated on mer., 30/07/2025 at 01:35:17.

