# Scoring Model Development
The general process used to generate all scoring models is presented below.
## Predictive Algorithms and R Packages Used
The _[caret](https://cran.r-project.org/web/packages/caret/index.html)_ and _[caretEnsemble](https://cran.r-project.org/web/packages/caretEnsemble/index.html)_ packages were used as wrappers for the following predictive algorithms:
* Random forest regression (package _[randomForest](https://cran.r-project.org/web/packages/randomForest/index.html)_)
* Cubist regression (package _[Cubist](https://cran.r-project.org/package=Cubist)_)
* Support vector machines with a radial kernel (package _[kernlab](https://cran.r-project.org/package=kernlab)_)
* Elastic net regression (package _[glmnet](https://cran.r-project.org/package=glmnet)_)
* Bagged multivariate adaptive regression splines (package _[earth](https://cran.r-project.org/package=earth)_)
* Stochastic gradient boosted trees (package _[gbm](https://cran.r-project.org/package=gbm)_)
* Partial least squares regression (package _[pls](https://cran.r-project.org/package=pls)_)

These algorithms are described in detail in the following references (among others):
* Hastie, T., Tibshirani, R., & Friedman, J. (2009). _The elements of statistical learning: Data mining, inference, and prediction_ (2nd ed.). Springer. [https://doi.org/10.1007/b94608](https://doi.org/10.1007/b94608)
* Kuhn, M., & Johnson, K. (2013). _Applied predictive modeling._ Springer. [https://doi.org/10.1007/978-1-4614-6849-3](https://doi.org/10.1007/978-1-4614-6849-3) 

## Steps
The following flowchart provides an overview of the scoring model development workflow, with more details on some steps provided below.

![](https://blogs.ubc.ca/mercer/files/2020/05/model_flow_chart.png)

### 1. Import Data
Depending on the specific scoring model, ReaderBench, Coh-Metrix, and/or GAMET output files were imported into R using functions similar to the import_XXXX.R functions in writeAlizer (see [https://github.com/shmercer/writeAlizer/blob/master/R/file_utilities.R](https://github.com/shmercer/writeAlizer/blob/master/R/file_utilities.R))

### 2. Pre-Process Data
Two types of automated data pre-processing were done using the -preProcess()_ function in _caret_:
1. Type 1 (Select Predictors)
   * Predictors from the output file with near zero variance (defined based on defaults in the [nearZeroVar()](https://www.rdocumentation.org/packages/caret/versions/6.0-76/topics/nearZeroVar) function) were removed, and the remaining predictors were standardized.
   * Highly correlated | _r_ __<__ .90 | 