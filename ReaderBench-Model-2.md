# ReaderBench Model 2

## General Description

ReaderBench Model 2 is a simplified version of [Model 1](https://github.com/shmercer/writeAlizer/wiki/ReaderBench-Model-1.md) that better handles multi-paragraph compositions, and Model 2 is recommended for current use. Model 2 is an ensemble (formed by averaging predicted quality scores) of the following three sub-models:

* [ReaderBench Model 2a](https://github.com/shmercer/writeAlizer/wiki/ReaderBench-Model-2a---Variable-Importance)
* [ReaderBench Model 2b](https://github.com/shmercer/writeAlizer/wiki/ReaderBench-Model-2b---Variable-Importance)
* [ReaderBench Model 2c](https://github.com/shmercer/writeAlizer/wiki/ReaderBench-Model-2c---Variable-Importance)

Full details of each sub-model are available in the links above.

All of these models used ReaderBench scores on 7 min narrative writing samples ("I once had a magic pencil and ...") from students in the fall, winter, and spring of Grades 2-5 (Mercer et al., 2019) to predict holistic writing quality on the samples (elo ratings calculated from paired comparisons).

More details on the sample are available in Mercer et al. (2019).

Mercer, S. H., Keller-Margulis, M. A., Faith, E. L., Reid, E. K., & Ochs, S. (2019). The potential for automated text evaluation to improve the technical adequacy of written expression curriculum-based measurement. _Learning Disability Quarterly, 42_, 117-128. [https://doi.org/10.1177/0731948718803296](https://doi.org/10.1177/0731948718803296)
