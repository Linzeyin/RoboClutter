# RoboClutter

**Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes**

[English](README.md) | [简体中文](README.zh-CN.md)

> **Release in preparation.** The benchmark code and data are being prepared for public release. This repository currently provides the project overview and citation information.

## Overview

RoboClutter is a cluttered-manipulation benchmark built on [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO). It evaluates both task completion and disturbance to surrounding hazard objects, including how these outcomes vary across stages of task execution.

- **24 tasks** and **72 task/initial-state groups**.
- **216 matched layout pairs**, comprising **432 fixed layouts**.
- Two, four, or six designated hazard objects, with paired conditions without/with additional obstacles.
- Task success rate (SR), disturbance rate (DR), low-disturbance success rate (LDSR), and phase-level analysis.

The accompanying paper also introduces **OCC-WAM**, which jointly predicts future complete occupancy, video, and actions from past observations.

## Release status

The planned benchmark release includes:

- Fixed layouts and physical initial states.
- Simulation and policy interfaces.
- Recording, scoring, and aggregation tools.
- Installation and evaluation documentation.

Code, benchmark data, and installation instructions will be added to this repository when the release is ready. The paper link will be added once publicly available.

## Authors

Zhiyu Li, Pengfei Chen, Kaiwen Duan, Lingxi Xie, Jiannan Ge, Xinyue Huo, Dianmo Sheng, Qi Chu, Tao Gong, Nenghai Yu, and Qi Tian.

- **Corresponding authors:** Tao Gong and Qi Tian.
- **Project leader:** Pengfei Chen.
- **Team leader:** Lingxi Xie.

Affiliations: University of Science and Technology of China; Huawei Technologies Ltd.

## Citation

```bibtex
@misc{li2026roboclutter,
  title = {Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes},
  author = {Li, Zhiyu and Chen, Pengfei and Duan, Kaiwen and Xie, Lingxi and Ge, Jiannan and Huo, Xinyue and Sheng, Dianmo and Chu, Qi and Gong, Tao and Yu, Nenghai and Tian, Qi},
  year = {2026},
  url = {https://github.com/Linzeyin/RoboClutter}
}
```

A downloadable BibTeX entry is available in [CITATION.bib](CITATION.bib).
