---
layout: post
lng_pair: id_20261208_rfdpoly
title: "AI 开始设计自然界不存在的 RNA"
author: OpenSI-Labs
category: AI 与科学
tags: [RFDpoly, NA-MPNN, RNA design, David Baker, Nature Methods]
date: 2026-12-08 05:00:00 -0800
img: /assets/img/posts/2026-12-08-rfdpoly-rna-design.png
---

## 从蛋白质到 RNA

David Baker 因设计自然界不存在的蛋白质，获得 2024 年诺贝尔化学奖。12 月 7 日，他在华盛顿大学的团队把同样的本事用到了 RNA 上——它传递遗传指令、调控细胞、加速化学反应。《Nature Methods》两篇论文介绍了能发明新 RNA 形状的 AI 工具，实验也证实这些分子确实按设计折叠。

Baker 说："我们能创造从未存在过的 RNA 结构和蛋白质—RNA 复合体。"这不是比喻：其中一个设计与数据库里所有已知 RNA 结构比对，都无相近对应物。

## 先有形状，再选字母

设计 RNA 是两步拼图。先要一个三维形状，再要一串化学字母——A、U、G、C——让分子自己折成那个形状。任何一步出错，分子就会塌成别的东西。

团队把拼图分给两个模型。RFDpoly 是扩散模型，负责发明形状：从噪声出发，逐步锐化成 RNA、DNA 或蛋白质的骨架，还能听从"哪几段要配对"之类的指令。NA-MPNN 随后读取骨架、选定字母，它把蛋白质残基和 DNA、RNA 碱基放进同一张几何图里处理。

<figure>
<svg viewBox="0 0 680 300" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">先有形状，再选字母</text>
<rect x="15" y="65" width="200" height="125" rx="10" fill="#2e6fb0"/>
<text x="115" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">RFDpoly</text>
<text x="115" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">发明三维形状</text>
<text x="115" y="163" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">RNA · DNA · 蛋白质</text>
<rect x="240" y="65" width="200" height="125" rx="10" fill="#c0392b"/>
<text x="340" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">NA-MPNN</text>
<text x="340" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">选定字母</text>
<text x="340" y="163" text-anchor="middle" font-size="14" fill="#f5d6d0" font-family="sans-serif">A · U · G · C</text>
<rect x="465" y="65" width="200" height="125" rx="10" fill="#1a1a2e"/>
<text x="565" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">实验验证</text>
<text x="565" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">SHAPE-seq · cryo-EM</text>
<text x="565" y="163" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">42 / 50</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="90" y="220" width="500" height="48" rx="10" fill="#f4f1ea" stroke="#dddddd"/>
<text x="340" y="250" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">先定形状，再找能折成它的序列。</text>
</svg>
<figcaption>先定形状，再找能折成它的序列。</figcaption>
</figure>

这件事过去为什么难？RNA 很柔软，样本又少：截至 2025 年 1 月，蛋白质数据库里含 RNA 的结构约 9,000 个，含蛋白质的却有 235,000 个。早先的设计多是平面图案或刚性折纸。RFDpoly 学的是天然 RNA 的弯曲螺旋与特殊接触，还能走得更远。

## 实验说了算

屏幕上的设计不算数，团队把分子真的做了出来。50 个紧凑型 RNA 设计经化学探测（SHAPE-seq，能看出哪些部位配对）检验，42 个与目标图案吻合。其中一个用冷冻电镜得到 6.6 埃分辨率的重构，整体折叠与设计一致，交织的螺旋都在。一个设计的蛋白质—DNA 复合体更进一步：晶体结构与计算机模型只差 1.76 埃，在分子尺度上近乎完全一致。

<figure>
<svg viewBox="0 0 680 260" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">按设计折叠的 RNA</text>
<text x="30" y="95" font-size="15" fill="#333333" font-family="sans-serif">受测的 50 个紧凑设计</text>
<rect x="30" y="112" width="504" height="36" rx="6" fill="#2e6fb0"/>
<rect x="534" y="112" width="96" height="36" rx="6" fill="#d9dee6"/>
<text x="282" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">42</text>
<text x="582" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#555555" font-family="sans-serif">8</text>
<text x="340" y="190" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">50 个中 42 个在 SHAPE-seq 中吻合目标图案。</text>
</svg>
<figcaption>50 个中 42 个在 SHAPE-seq 中吻合目标图案。</figcaption>
</figure>

## 为什么重要

直接用途是 RNA 药物与分子传感器。更深一层：蛋白质设计之所以成立，是因为形状决定功能，而 AI 学会了提出自然界没试过的形状。如今 RNA 也跨过了这条线——它不再只是被读取的信息，而成为可工程化的材料，沿用"提出—制造—测量"的同一套设计循环。

局限也真实存在。这些是设计出的结构，还不是设计出的功能：折对只是入场券。RNA 结构预测仍远不如蛋白质准确，筛选设计更难。但 50 个中 42 个不是运气，是一条能跑通的流水线。

## 讨论

如果 AI 能发明自然界从未有过的 RNA 形状，应该先做哪一个：从零设计的 RNA 药物，还是能在细胞内感知并响应的 RNA 机器？

## 参考文献

Favor, A., Quijano, R., Chernova, E., et al. "De novo design of RNA and nucleoprotein complexes." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03340-2

Kubaney, A., Favor, A., et al. "Nucleic acid sequence design and protein–DNA specificity prediction with NA-MPNN." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03313-5

Stiffler, L. "From proteins to RNA: Nobel laureate David Baker's UW institute expands its AI design toolkit." *GeekWire*, 7 December 2026. https://www.geekwire.com/2026/from-proteins-to-rna-nobel-laureate-david-bakers-uw-institute-expands-its-ai-design-toolkit/
