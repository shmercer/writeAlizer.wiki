# Ensemble Weightings and Metric Importance

## ReaderBench Model 2b

This model used ReaderBench scores from 7 min narrative writing samples ("I once
had a magic pencil and ...") from 131 students in the winter of Grades 2-5 (Mercer et al., 2019) to predict holistic writing quality on the samples (elo ratings calculated from paired comparisons).

Highly correlated ReaderBench metrics (_r_ > |.90|) were excluded during pre-processing (see section on [Scoring Model Development](https://github.com/shmercer/writeAlizer/wiki/Scoring-Model-Development) for more details).

Mercer, S. H., Keller-Margulis, M. A., Faith, E. L., Reid, E. K., & Ochs, S. (2019). The potential for automated text evaluation to improve the technical adequacy of written expression curriculum-based measurement. _Learning Disability Quarterly, 42_, 117-128. [https://doi.org/10.1177/0731948718803296](https://doi.org/10.1177/0731948718803296)

### Algorithm Weightings in Ensemble

Abbreviations:
* all = ensemble model
* pls = partial least squares regression
* rf = random forest regression
* mars = bagged multivariate adaptive regression splines
* svm = support vector machines
* cube = cubist regression

The table below presents the linear weightings of each algorithm for the ensemble model.

| Intercept | pls    | rf     | mars   | svm    | cube   |
|:----------|:-------|:-------|:-------|:-------|:-------|
| -5.4658   | 0.2205 | 0.5768 | 0.2047 | 0.0528 | 0.0400 |

### Metric Importance in Each Algorithm and Ensemble

Each column sums to 100 (so values can be interpreted as % contribution to the model).

| Metric                                          | overall | pls  | rf   | mars  | svm  | cube  |
|:------------------------------------------------|:--------|:-----|:-----|:------|:-----|:------|
| Content.words                                   | 11.94   | 5.23 | 4.51 | 41.33 | 4.49 | 15.7  |
| WdEnt                                           | 8.27    | 5.15 | 5.03 | 19.27 | 4.44 | 21.01 |
| SynSoph                                         | 4.17    | 1.03 | 2.06 | 14.97 | 1.69 | 0     |
| LxcDiv                                          | 3.24    | 4.93 | 3.5  | 0     | 3.86 | 5.8   |
| AvgDepsSen_det                                  | 3.18    | 0.25 | 1.12 | 12.65 | 0.94 | 3.38  |
| TCorefChainDoc                                  | 2.63    | 4    | 2.76 | 0     | 2.45 | 6.76  |
| AvgChainSpan                                    | 2.28    | 3.64 | 2.57 | 0     | 2.88 | 1.45  |
| LexChainMaxSp                                   | 2.25    | 3.56 | 2.72 | 0     | 1.98 | 0     |
| TActCorefChainWd                                | 2.22    | 0.83 | 0.71 | 7.46  | 0.78 | 6.76  |
| Sentences                                       | 2.18    | 3.8  | 2.48 | 0     | 2.25 | 0     |
| AvgNounSen                                      | 2.07    | 0.89 | 1.54 | 4.33  | 0.64 | 6.52  |
| CharEnt                                         | 1.7     | 3.41 | 1.66 | 0     | 2.16 | 0.97  |
| RdbltyFlesch                                    | 1.36    | 0.46 | 1.91 | 0     | 1.18 | 5.56  |
| WdLettStdDev                                    | 1.31    | 2.58 | 1.31 | 0     | 2    | 0     |
| AvgSenAdjCoh_LeackockChodorow                   | 1.3     | 2.75 | 1.24 | 0     | 1.87 | 0     |
| FrqRhythmId                                     | 1.28    | 2.48 | 1.39 | 0     | 1.13 | 0     |
| AvgDepsSen_aux                                  | 1.25    | 0.94 | 1.69 | 0     | 0.97 | 3.38  |
| AvgWdLen                                        | 1.24    | 2.36 | 1.26 | 0     | 2.04 | 0     |
| AvgAOADoc_Bristol                               | 1.21    | 1.59 | 1.61 | 0     | 0.88 | 0     |
| AvgDepsSen_compound                             | 1.2     | 1.17 | 1.78 | 0     | 0.48 | 0     |
| AvgVoice                                        | 1.2     | 2.75 | 1.13 | 0     | 1.19 | 0     |
| AvgAOADoc_Shock                                 | 1.16    | 2.54 | 1.13 | 0     | 1.17 | 0     |
| TCorefChainBigSpan                              | 1.13    | 2.24 | 1.22 | 0     | 0.78 | 0     |
| AvgConnSen_addition                             | 1.07    | 1.31 | 1.29 | 0     | 1.31 | 1.69  |
| WdDiffWdStem                                    | 1.04    | 2.05 | 1.06 | 0     | 1.35 | 0     |
| AvgConnSen_logical_connectors                   | 1.03    | 1.49 | 1.11 | 0     | 1.27 | 2.17  |
| AvgCorefChain                                   | 1.01    | 2.38 | 0.9  | 0     | 1.32 | 0     |
| AggPronSen_third_person                         | 0.98    | 1.18 | 1.23 | 0     | 0.56 | 1.93  |
| AvgDepsSen_punct                                | 0.98    | 1.89 | 1.01 | 0     | 1.48 | 0     |
| AvgDepsSen_dep                                  | 0.95    | 1.01 | 1.31 | 0     | 1.07 | 0     |
| AvgRhythmUnitStreesSyll                         | 0.95    | 0.44 | 1.46 | 0     | 0.9  | 1.21  |
| AvgDepsSen_dobj                                 | 0.95    | 1.12 | 1.04 | 0     | 1.07 | 3.38  |
| AvgAdjectiveSen                                 | 0.91    | 0.44 | 1.47 | 0     | 0.9  | 0     |
| SenStdDevWd                                     | 0.9     | 2.04 | 0.69 | 0     | 1.52 | 1.21  |
| LexChainAvgSpan                                 | 0.87    | 1.85 | 0.77 | 0     | 1.88 | 0     |
| WdPathCntHypernymTree                           | 0.86    | 1.46 | 0.94 | 0     | 1.38 | 0     |
| AvgAOESen_InverseAverage                        | 0.85    | 0.71 | 1.27 | 0     | 0.81 | 0     |
| AvgDepsSen_mark                                 | 0.83    | 0.22 | 1.4  | 0     | 1.06 | 0     |
| WdPolysemyCnt                                   | 0.83    | 0.32 | 1.43 | 0     | 0.39 | 0     |
| AvgConnSen_reason_and_purpose                   | 0.82    | 0.35 | 1.3  | 0     | 0.7  | 0.97  |
| LangRhythmCoeff                                 | 0.8     | 1.15 | 1    | 0     | 0.92 | 0     |
| AvgConnSen_simple_subordinators                 | 0.78    | 0.11 | 1.3  | 0     | 1.47 | 0     |
| AvgDepsSen_xcomp                                | 0.76    | 0.11 | 1.25 | 0     | 1.6  | 0     |
| AvgAOASen_Bird                                  | 0.76    | 0.33 | 1.19 | 0     | 0.62 | 0.97  |
| AvgDepsSen_ccomp                                | 0.75    | 0.16 | 1.29 | 0     | 0.79 | 0     |
| RdbltyDaleChall                                 | 0.75    | 2.41 | 0.41 | 0     | 1.07 | 0     |
| AvgAOEDoc_InflectionPointPolynomial             | 0.73    | 0.7  | 1.06 | 0     | 0.65 | 0     |
| AvgAOESen_IndexAboveThreshold.0.3.              | 0.7     | 0.47 | 1.01 | 0     | 1.43 | 0     |
| AvgAOESen_IndexPolynomialFitAboveThreshold.0.3. | 0.7     | 0.55 | 1.01 | 0     | 1.13 | 0     |
| AggPronSen_indefinite                           | 0.7     | 0.09 | 1.07 | 0     | 1.64 | 1.21  |
| AvgDepsSen_cop                                  | 0.7     | 0.09 | 1.16 | 0     | 1.49 | 0     |
| AvgNmdEntSen                                    | 0.68    | 0.45 | 1.02 | 0     | 1.07 | 0     |
| AvgConnSen_contrasts                            | 0.68    | 0.32 | 1.03 | 0     | 0.59 | 1.21  |
| AvgConnSen_oppositions                          | 0.68    | 0.07 | 1.18 | 0     | 0.94 | 0     |
| AvgDepsSen_advcl                                | 0.67    | 0.03 | 1.13 | 0     | 1.31 | 0     |
| AvgAdverbSen                                    | 0.67    | 0.43 | 1.01 | 0     | 1.08 | 0     |
| AvgAOEDoc_IndexPolynomialFitAboveThreshold.0.3. | 0.66    | 0    | 1.14 | 0     | 1.18 | 0     |
| AvgDepsSen_nmod                                 | 0.66    | 0.74 | 0.76 | 0     | 1.35 | 1.21  |
| AvgAOADoc_Bird                                  | 0.65    | 0.95 | 0.77 | 0     | 1.11 | 0     |
| AvgDepsSen_amod                                 | 0.65    | 0.53 | 0.69 | 0     | 0.9  | 3.86  |
| AvgConnSen_semi_coordinators                    | 0.64    | 0.24 | 1.04 | 0     | 0.78 | 0     |
| WdMaxDpthHypernymTree                           | 0.62    | 1.46 | 0.46 | 0     | 1.61 | 0     |
| AvgAOASen_Shock                                 | 0.62    | 1.13 | 0.62 | 0     | 1.34 | 0     |
| AvgAOASen_Kuperman                              | 0.6     | 0.15 | 1.01 | 0     | 0.45 | 0.48  |
| AvgConnSen_temporal_connectors                  | 0.58    | 0.27 | 0.99 | 0     | 0.01 | 0     |
| AvgAOASen_Bristol                               | 0.57    | 0.38 | 0.87 | 0     | 0.67 | 0     |
| LangRhythmDiameter                              | 0.56    | 0.65 | 0.81 | 0     | 0.06 | 0     |
| AvgConnSen_order                                | 0.52    | 0.29 | 0.7  | 0     | 1    | 1.21  |
| AvgAOEDoc_IndexAboveThreshold.0.3.              | 0.5     | 0.01 | 0.79 | 0     | 1.65 | 0     |
| AvgRhythmUnits                                  | 0.5     | 0.73 | 0.57 | 0     | 1.13 | 0     |
| AvgAOADoc_Kuperman                              | 0.5     | 0.14 | 0.82 | 0     | 0.86 | 0     |
| AvgAOASen_Cortese                               | 0.49    | 0.13 | 0.83 | 0     | 0.66 | 0     |
| AvgInferenceDistChain                           | 0.48    | 0.87 | 0.51 | 0     | 0.71 | 0     |
| WdDiffLemmaStem                                 | 0.48    | 0.4  | 0.62 | 0     | 1.55 | 0     |
| SenAsson                                        | 0.42    | 0.99 | 0.4  | 0     | 0.15 | 0     |
| AvgDepsSen_mwe                                  | 0.41    | 0.66 | 0.52 | 0     | 0.07 | 0     |
| AvgDepsSen_neg                                  | 0.39    | 0.28 | 0.64 | 0     | 0    | 0     |
| AvgDepsSen_acl                                  | 0.33    | 0.45 | 0.46 | 0     | 0.03 | 0     |
| LxcSoph                                         | 0.31    | 0.39 | 0.35 | 0     | 0.92 | 0     |
| AvgAOEDoc_InverseLinearRegressionSlope          | 0.27    | 0.19 | 0.39 | 0     | 0.61 | 0     |
| AvgAOADoc_Cortese                               | 0.24    | 0.76 | 0.09 | 0     | 0.85 | 0     |
| WdSylCnt                                        | 0.23    | 0.83 | 0    | 0     | 1.29 | 0     |
| LangRhythmId                                    | 0.03    | 0.09 | 0.03 | 0     | 0    | 0     |
