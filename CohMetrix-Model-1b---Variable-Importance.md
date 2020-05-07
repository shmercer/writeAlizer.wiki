# Ensemble Weightings and Metric Importance

## Coh-Metrix Model 1b

This model used Coh-Metrix scores from 7 min narrative writing samples ("I once
had a magic pencil and ...") from 131 students in the winter of Grades 2-5 (Mercer et al., 2019) to predict holistic writing quality on the samples (elo ratings calculated from paired comparisons).

Highly correlated Coh-Metrix metrics (_r_ > |.90|) were excluded during pre-processing (see section on [Scoring Model Development](https://github.com/shmercer/writeAlizer/wiki/Scoring-Model-Development) for more details).

Mercer, S. H., Keller-Margulis, M. A., Faith, E. L., Reid, E. K., & Ochs, S. (2019). The potential for automated text evaluation to improve the technical adequacy of written expression curriculum-based measurement. _Learning Disability Quarterly, 42_, 117-128. [https://doi.org/10.1177/0731948718803296](https://doi.org/10.1177/0731948718803296)

### Algorithm Weightings in Ensemble

Abbreviations:
* all = ensemble model
* gbm = stochastic gradient boosted trees
* pls = partial least squares regression
* svm = support vector machines
* enet = elastic net regression
* rf = random forest regression
* mars = bagged multivariate adaptive regression splines
* cube = cubist regression

The table below presents the linear weightings of each algorithm for the ensemble model.

| Intercept | gbm    | pls     | svm    | enet   | rf     | mars   | cube   |
|:----------|:-------|:--------|:-------|:-------|:-------|:-------|:-------|
| -9.468    | 0.2532 | -0.0876 | 0.2097 | 0.0554 | 0.2458 | 0.2979 | 0.0974 |

### Metric Importance in Each Algorithm and Ensemble

Each column sums to 100 (so values can be interpreted as % contribution to the model).

Detailed information on Coh-Metrix abbreviations and indices is available [here](http://cohmetrix.memphis.edu/cohmetrixhome/documentation_indices.html).

| Metric    | all   | gbm   | pls  | svm  | enet  | rf   | mars  | cube  |
|:----------|:------|:------|:-----|:-----|:------|:-----|:------|:------|
| DESWC     | 20.79 | 30    | 7.75 | 3.44 | 27.38 | 7.68 | 37.87 | 27.6  |
| LDMTLD    | 6.27  | 12.21 | 3.55 | 1.94 | 3.85  | 4.41 | 8.17  | 3.39  |
| DESWLlt   | 6.11  | 3.24  | 1.99 | 1.08 | 6.03  | 2.23 | 14.98 | 13.8  |
| CRFCWO1d  | 5.2   | 0.54  | 1.57 | 1.71 | 0.35  | 1.98 | 19.51 | 0     |
| LSAGN     | 4.28  | 7.08  | 2.73 | 2.24 | 1.41  | 3.97 | 0     | 17.19 |
| RDL2      | 3.21  | 0.71  | 1.62 | 1.3  | 0     | 1.12 | 11.39 | 0     |
| DESPL     | 2.56  | 0.19  | 3.82 | 1.84 | 6.29  | 2.53 | 5.18  | 0     |
| SYNLE     | 1.48  | 3.13  | 0.87 | 1.41 | 1.45  | 2.12 | 0     | 0.48  |
| LSAGNd    | 1.29  | 0.53  | 1.67 | 1.39 | 0     | 1.34 | 0     | 7.02  |
| WRDVERB   | 1.28  | 1.66  | 1.91 | 1.32 | 3.02  | 2.19 | 0     | 0     |
| WRDPRP3s  | 1.2   | 1.06  | 2.64 | 1.2  | 3.48  | 2.15 | 0     | 0     |
| RDFRE     | 1.17  | 1.26  | 2.36 | 0.2  | 0     | 2.28 | 0     | 3.39  |
| WRDIMGc   | 1.1   | 1.23  | 0.57 | 0.96 | 3.24  | 1.06 | 0     | 3.39  |
| DESSLd    | 1.07  | 0.9   | 0.91 | 1.18 | 0     | 0.93 | 1.95  | 0     |
| LDTTRa    | 1.06  | 0.96  | 3.04 | 0.83 | 0     | 1.12 | 0     | 3.39  |
| SYNMEDpos | 1.05  | 0.29  | 2.03 | 1.57 | 0     | 1.54 | 0     | 3.39  |
| WRDNOUN   | 1.02  | 0.83  | 1.48 | 1.39 | 5.64  | 1.14 | 0     | 0     |
| PCCNCz    | 1.01  | 0.78  | 1.56 | 1.26 | 0     | 1.22 | 0     | 3.39  |
| WRDHYPnv  | 1.01  | 1.06  | 0.45 | 1.07 | 1.76  | 1.1  | 0     | 3.39  |
| DESWLltd  | 0.95  | 1.21  | 0.88 | 1.2  | 2.76  | 1.52 | 0     | 0     |
| LSASSp    | 0.91  | 0.91  | 1.57 | 1.34 | 0     | 1.92 | 0     | 0     |
| WRDHYPv   | 0.88  | 0.72  | 1.87 | 1.14 | 2.79  | 1.32 | 0     | 0     |
| PCCNCp    | 0.88  | 0     | 1.25 | 1.28 | 1.4   | 1.19 | 0     | 3.39  |
| SMCAUSwn  | 0.87  | 1.08  | 1.35 | 1.6  | 2.18  | 0.78 | 0     | 0     |
| LSASS1d   | 0.86  | 0.25  | 1.96 | 1.47 | 3.26  | 1.3  | 0     | 0     |
| CNCAdd    | 0.84  | 0.74  | 1.13 | 0.8  | 1.85  | 0.53 | 0     | 3.39  |
| SYNNP     | 0.82  | 1.25  | 1.32 | 0.72 | 4.14  | 0.68 | 0     | 0     |
| DESWLsy   | 0.82  | 0.76  | 0.59 | 1.01 | 0     | 1.33 | 0.84  | 0     |
| DESWLsyd  | 0.81  | 1.52  | 0.69 | 1.28 | 0     | 0.96 | 0.13  | 0     |
| WRDFRQmc  | 0.75  | 0.84  | 0.92 | 0.99 | 2.76  | 1.03 | 0     | 0     |
| PCVERBz   | 0.74  | 0.37  | 1.53 | 1.4  | 0     | 1.59 | 0     | 0     |
| PCREFp    | 0.73  | 0     | 0.41 | 0.55 | 5.81  | 0.26 | 0     | 3.39  |
| CRFAOa    | 0.72  | 0.22  | 1.88 | 1.32 | 0     | 1.6  | 0     | 0     |
| DRVP      | 0.71  | 1.3   | 0.17 | 0.73 | 2.1   | 1.01 | 0     | 0     |
| CRFCWOad  | 0.71  | 0.1   | 1.93 | 1.51 | 0     | 1.49 | 0     | 0     |
| SMCAUSv   | 0.68  | 1.02  | 1.48 | 0.65 | 0     | 1.26 | 0     | 0     |
| PCSYNz    | 0.68  | 0.41  | 1.89 | 0.69 | 0     | 1.78 | 0     | 0     |
| PCNARz    | 0.67  | 0.59  | 1.31 | 1.29 | 0     | 1.15 | 0     | 0     |
| CRFCWO1   | 0.67  | 0.42  | 1.72 | 1.38 | 0     | 1.12 | 0     | 0     |
| CRFANPa   | 0.66  | 0.22  | 1.25 | 1.25 | 0     | 1.57 | 0     | 0     |
| CRFNOa    | 0.66  | 0.63  | 0.71 | 1.5  | 0     | 1.08 | 0     | 0     |
| DRPP      | 0.66  | 0.69  | 1.38 | 0.81 | 2.9   | 0.69 | 0     | 0     |
| CNCTemp   | 0.65  | 0.55  | 0.28 | 1.47 | 0.68  | 1.12 | 0     | 0     |
| SMINTEr   | 0.63  | 0.72  | 1.23 | 0.55 | 0     | 1.56 | 0     | 0     |
| CNCNeg    | 0.62  | 1.15  | 0.39 | 0.92 | 0     | 0.95 | 0     | 0     |
| LDTTRc    | 0.62  | 0.65  | 1.34 | 1.03 | 0.22  | 0.99 | 0     | 0     |
| WRDADV    | 0.62  | 0.62  | 0.79 | 0.93 | 0     | 1.4  | 0     | 0     |
| SMINTEp   | 0.61  | 0.13  | 1.26 | 1.31 | 0     | 1.38 | 0     | 0     |
| WRDFRQa   | 0.6   | 1.08  | 1.08 | 0.8  | 0     | 0.8  | 0     | 0     |
| SMCAUSlsa | 0.58  | 0.83  | 0.64 | 0.6  | 0     | 1.33 | 0     | 0     |
| SMCAUSvp  | 0.58  | 0.33  | 1.47 | 1.12 | 0     | 1.08 | 0     | 0     |
| CNCAll    | 0.58  | 0.92  | 1.12 | 0.75 | 1.02  | 0.64 | 0     | 0     |
| SYNSTRUTa | 0.56  | 0.4   | 1.51 | 0.94 | 0     | 1.03 | 0     | 0     |
| WRDADJ    | 0.55  | 1.43  | 0.3  | 0.4  | 0.51  | 0.72 | 0     | 0     |
| WRDMEAc   | 0.54  | 0.65  | 0.09 | 1.1  | 0     | 1.05 | 0     | 0     |
| DRNP      | 0.53  | 0.53  | 1.42 | 0.45 | 0     | 1.25 | 0     | 0     |
| PCTEMPp   | 0.52  | 0.51  | 1.21 | 0.8  | 0     | 0.95 | 0     | 0     |
| PCVERBp   | 0.52  | 0     | 0.91 | 1.17 | 0     | 1.3  | 0     | 0     |
| SMCAUSr   | 0.52  | 0.25  | 1.49 | 0.08 | 0     | 1.87 | 0     | 0     |
| PCSYNp    | 0.51  | 0.01  | 1.27 | 0.44 | 0     | 1.82 | 0     | 0     |
| CNCCaus   | 0.5   | 0.62  | 0.42 | 0.72 | 0     | 1.12 | 0     | 0     |
| WRDPRO    | 0.49  | 0.65  | 0.75 | 0.93 | 0.14  | 0.62 | 0     | 0     |
| WRDAOAc   | 0.48  | 0.84  | 0.97 | 0.55 | 0     | 0.7  | 0     | 0     |
| PCNARp    | 0.46  | 0     | 1.14 | 1.07 | 0     | 0.96 | 0     | 0     |
| CNCTempx  | 0.45  | 0.46  | 0.67 | 0.68 | 0     | 0.99 | 0     | 0     |
| WRDFRQc   | 0.42  | 0.49  | 0.25 | 0.78 | 0     | 0.85 | 0     | 0     |
| PCCONNp   | 0.39  | 0.8   | 0.87 | 0.29 | 0     | 0.57 | 0     | 0     |
| DRNEG     | 0.37  | 0.17  | 0.47 | 0.85 | 0.01  | 0.75 | 0     | 0     |
| WRDPOLc   | 0.36  | 0.19  | 0.72 | 0.73 | 0     | 0.72 | 0     | 0     |
| CNCLogic  | 0.35  | 0.26  | 0.34 | 0.7  | 1.58  | 0.35 | 0     | 0     |
| DESSC     | 0.34  | 0     | 0    | 1.84 | 0     | 0    | 0     | 0     |
| PCREFz    | 0.33  | 0.51  | 0.84 | 0.55 | 0     | 0.3  | 0     | 0     |
| SYNMEDwrd | 0.32  | 0     | 0    | 1.72 | 0     | 0    | 0     | 0     |
| WRDFAMc   | 0.31  | 0.46  | 0    | 0.71 | 0     | 0.42 | 0     | 0     |
| LSASSpd   | 0.3   | 0     | 0    | 1.61 | 0     | 0    | 0     | 0     |
| PCDCp     | 0.29  | 0.25  | 0.78 | 0.71 | 0     | 0.25 | 0     | 0     |
| SYNMEDlem | 0.29  | 0     | 0    | 1.57 | 0     | 0    | 0     | 0     |
| WRDHYPn   | 0.29  | 0.36  | 1.3  | 0.66 | 0     | 0    | 0     | 0     |
| CRFSOa    | 0.28  | 0     | 0    | 1.53 | 0     | 0    | 0     | 0     |
| DRAP      | 0.26  | 0.3   | 0.38 | 0.69 | 0     | 0.21 | 0     | 0     |
| LSASS1    | 0.26  | 0     | 0    | 1.44 | 0     | 0    | 0     | 0     |
| CRFCWOa   | 0.25  | 0     | 0    | 1.37 | 0     | 0    | 0     | 0     |
| WRDCNCc   | 0.21  | 0     | 0    | 1.12 | 0     | 0    | 0     | 0     |
| SYNSTRUTt | 0.21  | 0     | 0    | 1.13 | 0     | 0    | 0     | 0     |
| PCTEMPz   | 0.21  | 0     | 0    | 1.14 | 0     | 0    | 0     | 0     |
| SMTEMP    | 0.19  | 0     | 0    | 1.02 | 0     | 0    | 0     | 0     |
| CRFANP1   | 0.19  | 0     | 0    | 1.02 | 0     | 0    | 0     | 0     |
| PCDCz     | 0.18  | 0     | 0    | 0.99 | 0     | 0    | 0     | 0     |
| WRDPRP3p  | 0.17  | 0     | 0.55 | 0    | 0     | 0.71 | 0     | 0     |
| CNCADC    | 0.15  | 0     | 0    | 0.84 | 0     | 0    | 0     | 0     |
| CNCPos    | 0.14  | 0     | 0    | 0.75 | 0     | 0    | 0     | 0     |
| PCCONNz   | 0.12  | 0     | 0    | 0.65 | 0     | 0    | 0     | 0     |
| CRFAO1    | 0.1   | 0     | 0    | 0.53 | 0     | 0    | 0     | 0     |
| DESSL     | 0.08  | 0     | 0    | 0.42 | 0     | 0    | 0     | 0     |
| RDFKGL    | 0.06  | 0     | 0    | 0.32 | 0     | 0    | 0     | 0     |
| CRFSO1    | 0.04  | 0     | 0    | 0.2  | 0     | 0    | 0     | 0     |
| CRFNO1    | 0.02  | 0     | 0    | 0.08 | 0     | 0    | 0     | 0     |
