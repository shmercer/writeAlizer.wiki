# Ensemble Weightings and Metric Importance

## Coh-Metrix Model 1a

This model used Coh-Metrix scores from 7 min narrative writing samples ("I once
had a magic pencil and ...") from 136 students in the fall of Grades 2-5 (Mercer et al., 2019) to predict holistic writing quality on the samples (elo ratings calculated from paired comparisons).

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

| Intercept | gbm    | pls    | svm    | enet    | rf    | mars   | cube  |
|:----------|:-------|:-------|:-------|:--------|:------|:-------|:------|
| -10.8465  | 0.0266 | 0.1506 | 0.2663 | -0.0302 | 0.296 | 0.2609 | 0.136 |

### Metric Importance in Each Algorithm and Ensemble

Each column sums to 100 (so values can be interpreted as % contribution to the model).

Detailed information on Coh-Metrix abbreviations and indices is available [here](http://cohmetrix.memphis.edu/cohmetrixhome/documentation_indices.html).

| Metric    | all   | gbm   | pls  | svm  | enet  | rf   | mars  | cube  |
|:----------|:------|:------|:-----|:-----|:------|:-----|:------|:------|
| DESWC     | 19.42 | 42.06 | 5.86 | 4.76 | 26.22 | 7.84 | 45.19 | 26.59 |
| DESWLlt   | 6.35  | 2.43  | 2.98 | 1.91 | 5.72  | 2.26 | 13.18 | 13.19 |
| LDMTLD    | 4.88  | 8.17  | 4.01 | 3.11 | 6.4   | 4.13 | 4.19  | 10.99 |
| PCCONNp   | 4.75  | 0.03  | 0    | 0.53 | 1.42  | 0.59 | 18.28 | 0     |
| PCNARp    | 3.13  | 0     | 1.76 | 0.8  | 0     | 1.17 | 10.1  | 0     |
| WRDHYPn   | 2.82  | 3.15  | 2.9  | 1.83 | 7.62  | 2.16 | 0     | 10.99 |
| PCVERBp   | 2.35  | 0     | 0.99 | 0.6  | 0     | 1.23 | 7.35  | 0     |
| DESPL     | 1.57  | 0.67  | 3.22 | 1.72 | 2.63  | 1.65 | 1.53  | 0     |
| SYNSTRUTa | 1.39  | 1.21  | 0.85 | 1.12 | 3.49  | 2.74 | 0     | 2.42  |
| PCDCp     | 1.28  | 1.12  | 2    | 1.08 | 0     | 2.72 | 0     | 0.88  |
| DESWLsy   | 1.26  | 0.48  | 2.09 | 1.23 | 1.3   | 1.34 | 0     | 3.08  |
| CNCTempx  | 1.25  | 1.24  | 0.89 | 1.99 | 1.97  | 1.73 | 0     | 1.54  |
| LDTTRa    | 1.25  | 0.48  | 2.01 | 0.89 | 2.69  | 1.65 | 0     | 3.08  |
| WRDFRQa   | 1.23  | 1.38  | 1.86 | 1.58 | 1.86  | 0.82 | 0     | 3.08  |
| WRDVERB   | 1.16  | 1.48  | 1.04 | 0.69 | 3.13  | 1.79 | 0     | 3.08  |
| LSASSpd   | 1.11  | 0.1   | 1.95 | 1.43 | 3.46  | 1.39 | 0     | 1.54  |
| CNCTemp   | 1.07  | 1.06  | 0.93 | 1.51 | 1.89  | 1.48 | 0     | 1.54  |
| CNCADC    | 1     | 0.88  | 1.12 | 1.89 | 0     | 1.61 | 0     | 0     |
| SMINTEp   | 0.99  | 1.86  | 0.75 | 1.33 | 3.22  | 1.3  | 0     | 1.54  |
| SMCAUSwn  | 0.99  | 0.82  | 1.4  | 1.72 | 0     | 1.64 | 0     | 0     |
| DESWLsyd  | 0.98  | 2.02  | 1.97 | 1.03 | 2.25  | 1.54 | 0     | 0.66  |
| CRFCWO1d  | 0.97  | 1.03  | 1.67 | 1.5  | 0     | 1.64 | 0     | 0     |
| PCNARz    | 0.95  | 0.74  | 1.29 | 0.88 | 3.68  | 1.5  | 0     | 1.54  |
| WRDHYPnv  | 0.94  | 0.1   | 1.9  | 0.97 | 0     | 1.23 | 0     | 1.54  |
| WRDPRO    | 0.94  | 1.26  | 1.77 | 1.28 | 0     | 1.68 | 0     | 0     |
| DESSLd    | 0.93  | 0.15  | 1.67 | 1.09 | 0     | 1.79 | 0.18  | 0     |
| DESWLltd  | 0.93  | 1.34  | 2.3  | 1.28 | 1.04  | 1.35 | 0     | 0     |
| DRPP      | 0.93  | 0.99  | 2.18 | 1.12 | 0.47  | 1.62 | 0     | 0     |
| CNCLogic  | 0.91  | 1.16  | 1.42 | 1.36 | 1.86  | 0.99 | 0     | 1.1   |
| LSAGN     | 0.86  | 0.52  | 2.55 | 1.44 | 0     | 0.94 | 0     | 0     |
| PCCONNz   | 0.83  | 1.35  | 1.09 | 1.09 | 0     | 1.21 | 0     | 0.88  |
| CRFCWOad  | 0.82  | 0.32  | 1.51 | 1.44 | 0     | 1.24 | 0     | 0     |
| WRDADV    | 0.81  | 0.07  | 1.3  | 1.24 | 0     | 1.51 | 0     | 0     |
| RDFRE     | 0.81  | 0.86  | 1.29 | 0.98 | 2.81  | 1.65 | 0     | 0     |
| LSASS1d   | 0.8   | 0.4   | 1.55 | 1.38 | 0.22  | 1.17 | 0     | 0     |
| WRDFRQmc  | 0.8   | 1.22  | 1.35 | 0.32 | 0     | 1.92 | 0     | 0.66  |
| LDTTRc    | 0.8   | 0.36  | 1.82 | 0.98 | 0.02  | 1.48 | 0     | 0     |
| PCVERBz   | 0.8   | 0.11  | 1.55 | 0.87 | 0     | 0.93 | 0     | 1.54  |
| DRNP      | 0.77  | 0.25  | 1.73 | 0.66 | 0     | 1.71 | 0     | 0     |
| WRDCNCc   | 0.72  | 1.35  | 1.07 | 0.64 | 3.32  | 0    | 0     | 3.08  |
| CRFNOa    | 0.72  | 0.4   | 0.74 | 1.33 | 0.63  | 1.25 | 0     | 0     |
| CNCPos    | 0.71  | 0.33  | 0.88 | 1.02 | 0.09  | 0.64 | 0     | 1.54  |
| SYNMEDpos | 0.71  | 1.89  | 1.75 | 1.08 | 0     | 0.86 | 0     | 0     |
| LSAGNd    | 0.68  | 0.78  | 1.5  | 1.1  | 0.83  | 0.94 | 0     | 0     |
| CNCCaus   | 0.63  | 0.09  | 1.11 | 1.17 | 0     | 0.91 | 0     | 0     |
| DRVP      | 0.63  | 1.02  | 0.82 | 0.6  | 0.03  | 0.7  | 0     | 1.54  |
| DRNEG     | 0.63  | 0.4   | 0.76 | 1.13 | 0.03  | 1.09 | 0     | 0     |
| CRFCWOa   | 0.61  | 0.32  | 0.46 | 1.25 | 0     | 0.98 | 0     | 0     |
| RDL2      | 0.61  | 0.3   | 0.31 | 0.87 | 0     | 1.45 | 0     | 0     |
| WRDPOLc   | 0.61  | 0.56  | 0.85 | 1.57 | 0     | 0.5  | 0     | 0     |
| WRDIMGc   | 0.61  | 0.19  | 0.14 | 0.74 | 0     | 0.87 | 0     | 1.54  |
| SMCAUSr   | 0.6   | 0.32  | 1.58 | 0.23 | 0.02  | 1.5  | 0     | 0     |
| WRDFAMc   | 0.6   | 1.32  | 1.09 | 0.86 | 1.25  | 0.96 | 0     | 0     |
| LSASSp    | 0.59  | 0.14  | 0.79 | 1.05 | 0     | 0.99 | 0     | 0     |
| SMINTEr   | 0.59  | 0.58  | 1.83 | 0.36 | 0     | 1.22 | 0     | 0     |
| SMCAUSlsa | 0.59  | 0.48  | 0.24 | 1.01 | 0.69  | 1.25 | 0     | 0     |
| WRDAOAc   | 0.59  | 0.24  | 1.66 | 0.94 | 0.16  | 0.74 | 0     | 0     |
| SMCAUSvp  | 0.54  | 0.02  | 0.93 | 1.33 | 0     | 0.46 | 0     | 0     |
| DRAP      | 0.54  | 0.23  | 0.46 | 0.94 | 0     | 1.05 | 0     | 0     |
| WRDHYPv   | 0.54  | 1.15  | 0.28 | 1.17 | 1.97  | 0.75 | 0     | 0     |
| PCTEMPp   | 0.53  | 0.38  | 1.05 | 0.38 | 0     | 0.82 | 0     | 0.88  |
| SYNLE     | 0.49  | 0.34  | 1.13 | 0.62 | 1.27  | 0.83 | 0     | 0     |
| PCDCz     | 0.48  | 0     | 0    | 1.93 | 0     | 0    | 0     | 0     |
| CRFANPa   | 0.46  | 0.18  | 0.76 | 0.77 | 0     | 0.78 | 0     | 0     |
| WRDNOUN   | 0.44  | 0.54  | 0.56 | 0.53 | 0     | 0.97 | 0     | 0     |
| DESSC     | 0.43  | 0     | 0    | 1.72 | 0     | 0    | 0     | 0     |
| CNCNeg    | 0.43  | 0     | 0    | 1.74 | 0     | 0    | 0     | 0     |
| WRDPRP3s  | 0.41  | 0.28  | 0.76 | 0.45 | 1.91  | 0.85 | 0     | 0     |
| PCREFp    | 0.4   | 0     | 0.06 | 0.46 | 0     | 1.13 | 0     | 0     |
| PCREFz    | 0.39  | 0.33  | 0.47 | 0.43 | 0     | 0.94 | 0     | 0     |
| WRDADJ    | 0.38  | 0.08  | 0.99 | 0.59 | 0     | 0.51 | 0     | 0     |
| PCCNCz    | 0.38  | 0.26  | 1.18 | 0.32 | 0     | 0.73 | 0     | 0     |
| CRFCWO1   | 0.37  | 0     | 0    | 1.5  | 0     | 0    | 0     | 0     |
| SMCAUSv   | 0.35  | 0.38  | 0.39 | 0.53 | 0     | 0.68 | 0     | 0     |
| WRDMEAc   | 0.34  | 1.04  | 0.21 | 0.57 | 2.34  | 0.56 | 0     | 0     |
| CNCAdd    | 0.34  | 0     | 0    | 1.38 | 0     | 0    | 0     | 0     |
| WRDFRQc   | 0.34  | 0.53  | 0.54 | 0.83 | 0     | 0.28 | 0     | 0     |
| PCCNCp    | 0.32  | 0     | 0.57 | 0.13 | 0     | 0.93 | 0     | 0     |
| SYNSTRUTt | 0.32  | 0     | 0    | 1.28 | 0     | 0    | 0     | 0     |
| SYNNP     | 0.32  | 0.14  | 0.03 | 0.26 | 0     | 1.02 | 0     | 0     |
| LSASS1    | 0.32  | 0     | 0    | 1.3  | 0     | 0    | 0     | 0     |
| CRFSOa    | 0.31  | 0     | 0    | 1.25 | 0     | 0    | 0     | 0     |
| PCSYNp    | 0.29  | 0.55  | 0.68 | 0    | 0.13  | 0.85 | 0     | 0     |
| SYNMEDlem | 0.28  | 0     | 0    | 1.12 | 0     | 0    | 0     | 0     |
| SYNMEDwrd | 0.26  | 0     | 0    | 1.03 | 0     | 0    | 0     | 0     |
| RDFKGL    | 0.26  | 0     | 0    | 1.03 | 0     | 0    | 0     | 0     |
| WRDPRP3p  | 0.25  | 0.01  | 0.84 | 0.02 | 0     | 0.66 | 0     | 0     |
| CNCAll    | 0.22  | 0     | 0    | 0.91 | 0     | 0    | 0     | 0     |
| CRFAOa    | 0.21  | 0     | 0    | 0.84 | 0     | 0    | 0     | 0     |
| PCTEMPz   | 0.21  | 0     | 0    | 0.85 | 0     | 0    | 0     | 0     |
| DESSL     | 0.15  | 0     | 0    | 0.59 | 0     | 0    | 0     | 0     |
| SMTEMP    | 0.13  | 0     | 0    | 0.53 | 0     | 0    | 0     | 0     |
| CRFAO1    | 0.09  | 0     | 0    | 0.36 | 0     | 0    | 0     | 0     |
| CRFANP1   | 0.08  | 0     | 0    | 0.32 | 0     | 0    | 0     | 0     |
| PCSYNz    | 0.04  | 0     | 0    | 0.17 | 0     | 0    | 0     | 0     |
| CRFSO1    | 0.03  | 0     | 0    | 0.14 | 0     | 0    | 0     | 0     |
| CRFNO1    | 0.02  | 0     | 0    | 0.08 | 0     | 0    | 0     | 0     |
