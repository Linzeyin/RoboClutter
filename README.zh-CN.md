# RoboClutter

**Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes**

**超越任务成功：杂乱场景中操作安全性的基准评测与改进**

[English](README.md) | [简体中文](README.zh-CN.md)

> **正在准备公开发布。** 基准代码与数据正在整理中。目前本仓库提供项目介绍和引用信息。

## 项目介绍

RoboClutter 是基于 [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO) 构建的杂乱操作基准，同时评估任务完成情况与周围风险物体受到的扰动，并分析这些结果在任务执行不同阶段的变化。

- **24 个任务**、**72 个任务／初始状态组**。
- **216 组配对布局**，共 **432 个固定布局**。
- 每个布局包含 2、4 或 6 个指定风险物体，设置无／有额外障碍物的配对条件。
- 提供任务成功率（SR）、扰动率（DR）、低扰动成功率（LDSR）及阶段分析。

配套论文还提出了 **OCC-WAM**，根据历史观测联合预测未来的完整占据、视频和动作。

## 发布状态

计划发布的基准内容包括：

- 固定布局与物理初始状态。
- 仿真环境与策略接口。
- 在线记录、评分与汇总工具。
- 安装与评测文档。

代码、基准数据及安装说明将在整理完成后发布到本仓库。论文公开后将补充论文链接。

## 作者

Zhiyu Li、Pengfei Chen、Kaiwen Duan、Lingxi Xie、Jiannan Ge、Xinyue Huo、Dianmo Sheng、Qi Chu、Tao Gong、Nenghai Yu、Qi Tian。

- **共同通讯作者：** Tao Gong、Qi Tian。
- **项目负责人：** Pengfei Chen。
- **团队负责人：** Lingxi Xie。

作者单位：中国科学技术大学；华为技术有限公司。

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
