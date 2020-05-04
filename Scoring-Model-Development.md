# Scoring Model Development
The general process used to generate all scoring models is presented below.
## R Packages Used
The _[caret](https://cran.r-project.org/web/packages/caret/index.html)_ and _[caretEnsemble](https://cran.r-project.org/web/packages/caretEnsemble/index.html)_ packages were used as wrappers for the following predictive algorithms:
1. Random forest regression (package _[randomForest](https://cran.r-project.org/web/packages/randomForest/index.html)_)
2. Cubist regression (package _[Cubist](https://cran.r-project.org/package=Cubist)_)
3. Support vector machines with a radial kernel (package _[kernlab](https://cran.r-project.org/package=kernlab)_)
4. Elastic net regression (package _[glmnet](https://cran.r-project.org/package=glmnet)_)
## Steps
![](https://blogs.ubc.ca/mercer/files/2020/05/model_flow_chart.png)