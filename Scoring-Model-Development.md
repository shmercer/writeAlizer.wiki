# Scoring Model Development
The general process used to generate all scoring models is presented below.

## Predictive Algorithms and R Packages Used
The _[caret](https://cran.r-project.org/web/packages/caret/index.html)_ and _[caretEnsemble](https://cran.r-project.org/web/packages/caretEnsemble/index.html)_ packages were used as wrappers for the following predictive algorithms:
1. Random forest regression (package _[randomForest](https://cran.r-project.org/web/packages/randomForest/index.html)_)
2. Cubist regression (package _[Cubist](https://cran.r-project.org/package=Cubist)_)
3. Support vector machines with a radial kernel (package _[kernlab](https://cran.r-project.org/package=kernlab)_)
4. Elastic net regression (package _[glmnet](https://cran.r-project.org/package=glmnet)_)
5. Bagged multivariate adaptive regression splines (package _[earth](https://cran.r-project.org/package=earth)_)
6. Stochastic gradient boosted trees (package _[gbm](https://cran.r-project.org/package=gbm)_)
7. Partial least squares regression (package _[pls](https://cran.r-project.org/package=pls)_)

These algorithms are described in detail in the following references (among others):
* Hastie, T., Tibshirani, R., & Friedman, J. (2009). _The elements of statistical learning: Data mining, inference, and prediction_ (2nd ed.). Springer. [https://doi.org/10.1007/b94608](https://doi.org/10.1007/b94608)
* Kuhn, M., & Johnson, K. (2013). _Applied predictive modeling._ Springer. [https://doi.org/10.1007/978-1-4614-6849-3](https://doi.org/10.1007/978-1-4614-6849-3) 

## Steps
The following flowchart provides an overview of the scoring model development workflow, with more details on some steps provided below.

![](https://blogs.ubc.ca/mercer/files/2020/05/model_flow_chart2.png)

### 1. Import Data
Depending on the specific scoring model, ReaderBench, Coh-Metrix, and/or GAMET output files were imported into R using functions similar to the import_XXXX.R functions in writeAlizer (see [https://github.com/shmercer/writeAlizer/blob/master/R/file_utilities.R](https://github.com/shmercer/writeAlizer/blob/master/R/file_utilities.R))

### 2. Pre-Process Data
Two types of automated data pre-processing were done using the [_preProcess()_](https://www.rdocumentation.org/packages/caret/versions/6.0-86/topics/preProcess) function in _caret_:
1. Type 1 (Select Predictors)
   * Predictors from the output file with near zero variance (defined based on defaults in the [_nearZeroVar()_](https://www.rdocumentation.org/packages/caret/versions/6.0-76/topics/nearZeroVar) function) were removed, and the remaining predictors were standardized.
   * Highly correlated | _r_ > .90 | predictors were identified, with the predictor that had the highest mean correlation with all of the other predictors removed.
   * The reduced set of predictors was submitted to the next step of the analysis.
2. Type 2 (Extract Principal Components)
   * Predictors from the output file with near zero variance (defined based on defaults in the [_nearZeroVar()_](https://www.rdocumentation.org/packages/caret/versions/6.0-76/topics/nearZeroVar) function) were removed, and the remaining predictors were standardized.
   * Enough principal components to retain 95% of the total variance in the predictors were extracted.
   * Principal component scores were submitted to the next step of the analysis.

### 3. Determine Optimal Tuning Parameters

The following tuning hyperparameters were optimized based on resampling (repeated 10 fold) in _caret_. Each algorithm was tuned separately. Full descriptions of the tuning parameters are available in each package's documentation.
1. Random forest regression: mtry
2. Cubist regression: committees, neighbors
3. Support vector machines: sigma, C
4. Elastic net regression: alpha, lambda
5. Bagged multivariate adaptive regression splines: nprune, degree
6. Stochastic gradient boosted trees: n.trees, interaction.depth, shrinkage, n.minobsinnode
7. Partial least squares regression: ncomp

### 4. Final/Optimal Model for each Algorithm

A model for each algorithm was fit with the hyperparameters set to the optimal values found in Step 3, with bootstrapped (1000 samples) resampling-based cross-validation so that an ensemble model (weighting each algorithm) could be built based on the resamples. This step was done with the [_caretList()_](https://www.rdocumentation.org/packages/caretEnsemble/versions/2.0.1/topics/caretList) function of the _caretEnsemble_ package. This process is illustrated in more detail in the _caretEnsemble_ vignette: [https://cran.r-project.org/web/packages/caretEnsemble/vignettes/caretEnsemble-intro.html](https://cran.r-project.org/web/packages/caretEnsemble/vignettes/caretEnsemble-intro.html)

### 5. Estimate an Ensemble Model to Combine the Algorithms

The [_caretEnsemble()_](https://www.rdocumentation.org/packages/caretEnsemble/versions/2.0.1/topics/caretEnsemble) function was used to determine the optimal linear weighting of the algorithms that minimized RMSE (i.e., discrepancy between actual writing quality scores and predicted quality scores) in the resamples from Step 4. The [_varImp()_](https://www.rdocumentation.org/packages/caret/versions/6.0-86/topics/varImp) function of _caretEnsemble_ was used to generate estimates of relative predictor importance for the overall ensemble model and for each individual algorithm.

### 6. Generate Predicted Quality Scores from each Ensemble

The [_predict()_](https://www.rdocumentation.org/packages/caretEnsemble/versions/2.0.1/topics/predict.caretList) function of _caretEnsemble_ was used to generate/store predicted quality scores for the ensemble models.

### 7. Average Scores to get Final Predicted Quality Scores

The predicted scores from each ensemble were averaged to produce the final predictions.