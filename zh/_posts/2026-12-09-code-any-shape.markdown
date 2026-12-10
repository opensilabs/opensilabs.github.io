---
layout: post
lng_pair: id_20261209_code-any-shape
title: "一张图进去，可编辑的 3D 程序出来"
author: OpenSI-Labs
category: AI 模型
tags: [Code-Any-Shape, GeoFunc, 3D generation, vision-language model, arXiv]
date: 2026-12-09 05:00:00 -0800
img: /assets/img/posts/2026-12-09-code-any-shape.png
---

## 一座改不动的雕塑

大多数 3D 模型是网格：成千上万个小三角形拼成的表面，却什么都不记得。椅子的网格不知道哪些三角形是椅腿，想加长腿只能手工推顶点。

代码记得。一段用座面、四条腿和靠背拼出椅子的程序，每个部件都有尺寸和角度的数字，改一个数字就能改形状。12 月 7 日，约翰斯·霍普金斯大学 Zehan Zheng 与 Alan Yuille 团队发布 Code-Any-Shape：一个 40 亿参数的视觉语言模型，读一张图，一次写出这样的程序。程序在免费 3D 软件 Blender 里运行，生成那个物体。

## 难在哪里

早先的「图生程序」系统要么只限于机械 CAD 零件，要么像个耐心的学徒：写一段代码，渲染，和图片对比，修改，再来一遍。这个循环管用，但每一轮都要花时间和钱。

Code-Any-Shape 跳过了循环。关键是先教它一门值得说的语言。团队造了 GeoFunc，一种统一的几何语言，零件、家具、设备和有机形状都能写；又组装了 CAS-600K：61.7 万组「图像—3D 形状—生成它的程序」三元组，覆盖 1.98 万个类别、五个领域。约 52.1 万组从已有数据集翻译而来，9.6 万组由智能体流水线写成；每段程序都执行验证过。模型先模仿学习，再用强化学习按执行出的几何打分。

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">不是网格，是配方</text>
<rect x="15" y="80" width="140" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<rect x="55" y="105" width="60" height="45" fill="none" stroke="#2e6fb0" stroke-width="3"/>
<circle cx="72" cy="120" r="7" fill="#f2b134"/><path d="M55 150 L85 125 L100 140 L115 128 L115 150 Z" fill="#2e6fb0"/>
<text x="85" y="175" text-anchor="middle" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">一张图</text>
<text x="168" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="195" y="80" width="140" height="110" rx="10" fill="#2e6fb0"/>
<text x="265" y="125" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Code-Any-</text>
<text x="265" y="150" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Shape 4B</text>
<text x="265" y="175" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">一次生成</text>
<text x="348" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="375" y="80" width="140" height="110" rx="10" fill="#17365d"/>
<text x="445" y="115" text-anchor="middle" font-size="15" fill="#9fd08a" font-family="monospace">seat(w, d)</text>
<text x="445" y="140" text-anchor="middle" font-size="15" fill="#f2b134" font-family="monospace">leg(h=0.45)</text>
<text x="445" y="165" text-anchor="middle" font-size="15" fill="#ffffff" font-family="monospace">back(angle)</text>
<text x="528" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="555" y="80" width="115" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<path d="M585 150 L625 130 L650 145 L610 165 Z M585 150 L585 175 M610 165 L610 185 M650 145 L650 170 M625 130 L625 105 L650 115 L650 145" fill="none" stroke="#c0392b" stroke-width="3"/>
<text x="612" y="200" text-anchor="middle" font-size="14" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">可编辑 3D</text>
<text x="340" y="240" text-anchor="middle" font-size="15" fill="#444444" font-family="sans-serif">改一个数字，形状跟着变。</text>
</svg>
<figcaption>一张图变成一段程序；产品是程序，不是冻住的网格。</figcaption>
</figure>

## 数字，以及它的星号

在作者自建的 CAS-Bench 上——从全部 27 个来源抽取的 2,000 个物体——Code-Any-Shape 一次解出 80.7%，「解出」指生成的表面与参考形状的距离足够小。最强的前沿模型不用工具、一次写 Blender Python，解出 47.5%。与缓慢的「渲染—对比」智能体相比，作者报告质量相当、成本低约 200 倍，并在三个外部基准上领先。

庆祝之前先看星号。这是预印本，尚未同行评审；CAS-Bench 是作者自己的考卷。数据集里的输入图是固定角度、无纹理的干净渲染图，不是杂乱的手机照片。而且模型只恢复几何：没有表面纹理，没有材质，也不知道这把椅子坐不坐得住人。

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">CAS-Bench 解出的形状（2,000 个物体）</text>
<text x="20" y="105" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Code-Any-Shape-4B</text>
<rect x="20" y="118" width="484" height="38" rx="6" fill="#2e6fb0"/>
<text x="515" y="144" font-size="18" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">80.7%</text>
<text x="20" y="190" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">最强前沿模型，一次生成</text>
<rect x="20" y="203" width="285" height="38" rx="6" fill="#b0bec5"/>
<text x="316" y="229" font-size="18" font-weight="bold" fill="#546e7a" font-family="sans-serif">47.5%</text>
<text x="340" y="268" text-anchor="middle" font-size="14" fill="#444444" font-family="sans-serif">解出 = 与参考表面的距离小于 0.02（作者自建基准）。</text>
</svg>
<figcaption>80.7%，对照最强前沿模型一次写 Blender Python 的 47.5%。</figcaption>
</figure>

## 为什么仍然重要

网格是形状的照片，程序是它的配方。配方可像文本一样比差异、做版本、搜索、再创作。「高一点，比例不变」成了改一个参数。若「图生程序」继续进步，3D 设计的瓶颈将从雕刻表面转向表达意图。

## 讨论

当一张图能变成可编辑的程序，设计归谁：拍照的人、原物的制造者，还是写代码的模型？

## 参考文献

Zheng, Z., Cao, W., Wang, C., Wang, X., Xu Fei, E., Xie, J., Liu, Y., Chen, J. and Yuille, A. "Code Any Shape: Feedforward 3D Program Generation from a Single Image." *arXiv preprint* arXiv:2612.11712, 7 December 2026. https://arxiv.org/abs/2612.11712

Zheng, Z. et al. "CAS-600K dataset and CAS-Bench." *Hugging Face*, December 2026. https://huggingface.co/datasets/Dyfcalid/CAS-600K

"Code Any Shape: Feedforward 3D Program Generation from a Single Image." *Hugging Face Papers*, 7 December 2026. https://huggingface.co/papers/2612.11712
