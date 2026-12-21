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

The input generator leaves any existing arrays in place. Machine arithmetic can affect the last bits. Exact replication of the reported benchmark requires the archived arrays, output records and manifests. The stand-alone example and unit tests do not require those records.
