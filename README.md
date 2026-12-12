# RoboClutter

**Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes**

[English](README.md) | [简体中文](README.zh-CN.md)

## Overview

RoboClutter is a cluttered-manipulation benchmark built on [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO). It evaluates both task completion and disturbance to surrounding hazard objects, including how these outcomes vary across stages of task execution.

The benchmark includes **24 tasks and 432 fixed layouts**, covering two, four, or six hazard objects and paired conditions without/with additional obstacles.

Evaluation includes task success rate (SR), disturbance rate (DR), low-disturbance success rate (LDSR), and phase-level analysis.

The accompanying paper also introduces **OCC-WAM**, which jointly predicts future complete occupancy, video, and actions from past observations.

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
