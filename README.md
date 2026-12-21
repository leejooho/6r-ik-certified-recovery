# Joint selection and certified recovery for six-revolute manipulators

Research software by Joo-Ho Lee, Ritsumeikan University.

This project directly extends [UFCA-IK](https://wanweiwei07.github.io/ufca_ik/), the algebraic inverse kinematics framework of Weiwei Wan and Kensuke Harada. The original solver, its documentation and external benchmark inputs are distributed by the original authors.

* [Underlying UFCA-IK paper by Wan and Harada](https://arxiv.org/abs/2612.20644)
* [Preprint by Lee](https://arxiv.org/abs/2612.21225)

## Source distribution

[Download the source archive](6R_IK_Source_v1.0.0.zip) and extract it into an empty directory. It includes the solver, exact geometry checks, input generators, analysis scripts and tests. The examples generate synthetic inputs locally. Run the commands below from the extracted directory.

SHA-256  `f0beb98664433ba979b79e2ac5505ce7538f6e74810c6b7f72c77b54a77c35a0`

## Try the solver

Use Python 3.12 with assertions enabled and run the following from the extracted source directory.

    python -m pip install -r requirements.txt
    python -m ik6.examples
    python generate_inputs.py
    python demo.py
    python -m unittest discover -s tests

## What the results mean

The algorithm selects a retained triple, recovers configurations and checks a lower count against a proved upper count. The exact selection theorem assumes a finite, nonempty complex torus fiber. A regular projection alone does not certify a real solution list. The numerical procedure distinguishes complete, empty, local-only and unresolved cases for a specified nominal model. Hardware calibration, dynamics, collision checking and safe execution fall outside these checks.

See the solver notes in `ik6/README.md` and the experiment guide in `study/README.md` inside the archive. The scripts in analysis support the nominal model replay, joint-limit analysis and figures. The external packages in study/requirements-study.txt are needed only for the corresponding experiments.


## Reproduce the paper

Extract [the source archive](6R_IK_Source_v1.0.0.zip) and [the experimental records](6R_IK_Records_v1.0.0.zip) into the **same empty directory**. The two archives have no overlapping files. For an exact replay use the archived arrays. Skip the input generator in the example above. See `REPLAY.md` in the records archive for the table and figure index.

Records SHA-256  `2f0d6be6e303a866f013c0596a38871859922a6254ff8abfed37e1c229a44753`

    sha256sum -c SHA256SUMS
    python -m pip install -r requirements-replay.txt
    python reproduce.py --quick
    python analysis/selection.py
    python analysis/stops.py
    python analysis/model_replay.py
    python analysis/perturbations.py
    python analysis/tables.py
    python analysis/figures.py

The main replay checks 1,750 targets, 6,350 real configurations and 74 empty sets. The separate 300-target replay reuses a subset of the same targets. The model checks cover 224 spectral and 40 spherical-wrist cases. Timings refer to the original runs. The B1 and B2 inputs are available separately from [Wan and Harada](https://wanweiwei07.github.io/ufca_ik/). Only our derived results and certificates for those benchmarks are included.
