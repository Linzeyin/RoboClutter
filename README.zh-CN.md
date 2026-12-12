# RoboClutter

**Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes**

**超越任务成功：杂乱场景中操作安全性的基准评测与改进**

[English](README.md) | [简体中文](README.zh-CN.md)

## 项目介绍

RoboClutter 是基于 [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO) 构建的杂乱操作基准，同时评估任务完成情况与周围风险物体受到的扰动，并分析这些结果在任务执行不同阶段的变化。

基准包含 **24 个任务、432 个固定布局**，涵盖 2、4 或 6 个风险物体及无／有额外障碍物的配对场景。

评测指标包括任务成功率（SR）、扰动率（DR）、低扰动成功率（LDSR）及阶段分析。

配套论文还提出了 **OCC-WAM**，根据历史观测联合预测未来的完整占据、视频和动作。

## 引用

```bibtex
@misc{li2026roboclutter,
  title = {Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes},
  author = {Li, Zhiyu and Chen, Pengfei and Duan, Kaiwen and Xie, Lingxi and Ge, Jiannan and Huo, Xinyue and Sheng, Dianmo and Chu, Qi and Gong, Tao and Yu, Nenghai and Tian, Qi},
  year = {2026},
  url = {https://github.com/Linzeyin/RoboClutter}
}
```

可下载的 BibTeX 条目见 [CITATION.bib](CITATION.bib)。
