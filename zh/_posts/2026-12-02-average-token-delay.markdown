---
layout: post
lng_pair: id_20261202_atd
title: "说得越多，延迟越低？ATD 把输出的时长算回同传延迟"
author: OpenSI-Labs
category: 机器翻译
tags: [ATD, 平均词延迟, 同步翻译, 延迟指标, NAIST, INTERSPEECH 2023]
date: 2026-12-02 00:00:00 -0800
img: /assets/img/posts/2026-12-02-average-token-delay.png
---

## 摘要

同传系统最常用的延迟评分办法叫 AL，它量的是：系统开口翻译之前，先听了多少原文。这篇论文发现 AL 有个漏洞——它只看开口的早晚，不看一句话说完要花多久。于是译文越长、越啰嗦的系统，在 AL 的账上反而显得越快。作者提出新尺子 ATD，改按每个词"说完"的时刻算账：译得太长欠下的时间，会顺延记到后面的词头上。在论文的算例里，只有 ATD 和人类同传的金标准排序一致；在真实数据上，它和金标准的一致程度也是同类指标里最高的。

[上一篇](/zh/2026-12-01-simuleval)讲了 SimulEval 给同传立的三把尺子，其中最常用的是 AL（平均延迟）。这篇专挑 AL 的一个毛病，并提出新尺子 **ATD（平均词延迟，Average Token Delay）**。

**原论文**：Kano, Y., Sudoh, K., & Nakamura, S. (2023). *Average Token Delay: A Duration-aware Latency Metric for Simultaneous Translation*. arXiv:2311.14353（2023 年 11 月，v2）；本文是其会议论文 *Average Token Delay: A Latency Metric for Simultaneous Translation*（INTERSPEECH 2023，第 4469–4473 页）的扩展版。代码已实现于 [SimulEval](https://github.com/facebookresearch/SimulEval)。本文是对这篇论文的通俗解读。

## 慢的那个，AL 却说它快

人类同传研究里有个金标准叫 **EVS（耳听—发声时距）**：某个源词被说出，到它对应的译词被说出，中间隔了多久——这正是听众真实感受到的等待。论文比较了两个情形，区别只在第二块译文的长短：情形 1 的 EVS 平均约 **2.3**，情形 2 约 **3.7**，情形 2 明显更慢。可是 AL 却说：**情形 1 的 AL = 1.2，情形 2 的 AL = 0.25**——情形 2 快得多，排名完全相反。

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="330" viewBox="0 0 760 330" role="img">
<text x="380" y="28" text-anchor="middle" font-size="20" font-weight="bold">同一个例子，EVS 与 AL 给出相反的排名（示意）</text>
<text x="10" y="72" font-size="17" font-weight="bold">情形 1：输出不拖长</text>
<rect x="120" y="56" width="180" height="30" fill="#bcd3f5" stroke="#5b84c4"/><text x="210" y="77" text-anchor="middle" font-size="16">源块 1</text>
<rect x="306" y="56" width="180" height="30" fill="#bcd3f5" stroke="#5b84c4"/><text x="396" y="77" text-anchor="middle" font-size="16">源块 2</text>
<rect x="120" y="94" width="180" height="30" fill="#f5d9bc" stroke="#c48a5b"/><text x="210" y="115" text-anchor="middle" font-size="16">译块 1</text>
<rect x="306" y="94" width="180" height="30" fill="#f5d9bc" stroke="#c48a5b"/><text x="396" y="115" text-anchor="middle" font-size="16">译块 2</text>
<text x="510" y="98" font-size="16">EVS = 2.3（更快）</text>
<text x="510" y="122" font-size="16">AL = 1.2</text>
<text x="10" y="182" font-size="17" font-weight="bold">情形 2：第二块译文拖得很长</text>
<rect x="120" y="166" width="180" height="30" fill="#bcd3f5" stroke="#5b84c4"/><text x="210" y="187" text-anchor="middle" font-size="16">源块 1</text>
<rect x="306" y="166" width="180" height="30" fill="#bcd3f5" stroke="#5b84c4"/><text x="396" y="187" text-anchor="middle" font-size="16">源块 2</text>
<rect x="120" y="204" width="180" height="30" fill="#f5d9bc" stroke="#c48a5b"/><text x="210" y="225" text-anchor="middle" font-size="16">译块 1</text>
<rect x="306" y="204" width="330" height="30" fill="#f5d9bc" stroke="#c48a5b"/><text x="471" y="225" text-anchor="middle" font-size="16">译块 2（拖长）</text>
<text x="120" y="268" font-size="16">EVS = 3.7（听众等得更久）</text>
<text x="120" y="294" font-size="16" fill="#dc2626">AL = 0.25（反而显得更快！）</text>
<text x="120" y="320" font-size="16" fill="#555">论文图 1 的算例：AL 对长块输出给出更小的延迟，恰好与用户感受相反。</text>
</svg>
</figure>

为什么会算反？AL 是拿系统和一位零等待、匀速翻译的"理想译员"比：译文一拉长，"理想进度"就被往前推，系统什么都不用改，就显得追得更紧。上一篇讲过的 DAL 也没纠正过来（1.84 对 1.19，排名还是反的）。而长输出必然推迟后面所有内容。EVS 虽然最贴合感受，但要转写、打时间戳、做词对齐，太贵了，没人日常用得起。

## ATD：按"说完"的时刻算账

ATD 的出发点只有一句话：**输出本身也造成延迟，所以要按结束时刻算账。**把输入输出都看成一串 token（最小的计时单位：语音里把音频切成等长小片段，比如每段 300 毫秒算一个；文本里就是词或字）。对每个译词，用"译词的结束时刻"减去"对应源词的结束时刻"，再取平均：

**ATD(x, y) =（1/|y|）× Σ （ T(y_t) − T(x_{a(t)}) ）**

关键是"对应的源词"怎么定。诀窍是记一笔**欠账**：译出的内容比读入的多占了多少时长，要顺延。论文的例子：第一块输入 3 个词，系统却译出 4 个词——第 4 个译词只能对应到第 3 个源词；接着写第 5 个译词时，因为欠着 1 个词的账，它对应的也不是第 5 个源词，而是第 4 个。**多译出的词不会凭空消失，它把后面每个词的对应点都往回拉一格，账一直顺延下去。**

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="300" viewBox="0 0 760 300" role="img">
<text x="380" y="28" text-anchor="middle" font-size="20" font-weight="bold">ATD：比的是"结束时刻"，欠的账会顺延</text>
<text x="10" y="92" font-size="16">输入</text>
<g font-size="16" text-anchor="middle">
<rect x="110" y="70" width="76" height="34" fill="#bcd3f5" stroke="#5b84c4"/><text x="148" y="93">x₁</text>
<rect x="192" y="70" width="76" height="34" fill="#bcd3f5" stroke="#5b84c4"/><text x="230" y="93">x₂</text>
<rect x="274" y="70" width="76" height="34" fill="#bcd3f5" stroke="#5b84c4"/><text x="312" y="93">x₃</text>
<rect x="356" y="70" width="76" height="34" fill="#bcd3f5" stroke="#5b84c4"/><text x="394" y="93">x₄</text>
<rect x="438" y="70" width="76" height="34" fill="#bcd3f5" stroke="#5b84c4"/><text x="476" y="93">x₅</text>
</g>
<text x="10" y="192" font-size="16">输出</text>
<g font-size="16" text-anchor="middle">
<rect x="150" y="170" width="76" height="34" fill="#f5d9bc" stroke="#c48a5b"/><text x="188" y="193">y₁</text>
<rect x="232" y="170" width="76" height="34" fill="#f5d9bc" stroke="#c48a5b"/><text x="270" y="193">y₂</text>
<rect x="314" y="170" width="76" height="34" fill="#f5d9bc" stroke="#c48a5b"/><text x="352" y="193">y₃</text>
<rect x="396" y="170" width="76" height="34" fill="#f5d9bc" stroke="#c48a5b"/><text x="434" y="193">y₄</text>
<rect x="478" y="170" width="76" height="34" fill="#f5d9bc" stroke="#c48a5b"/><text x="516" y="193">y₅</text>
</g>
<g stroke="#2563eb" stroke-width="1.8" stroke-dasharray="5 4">
<line x1="226" y1="170" x2="186" y2="104"/>
<line x1="308" y1="170" x2="268" y2="104"/>
<line x1="390" y1="170" x2="350" y2="104"/>
<line x1="472" y1="170" x2="350" y2="104"/>
<line x1="554" y1="170" x2="432" y2="104"/>
</g>
<text x="10" y="248" font-size="16" fill="#555">虚线连的是"对应的结束时刻"：第一块多译了一个词（y₄），它只能对应到 x₃；</text>
<text x="10" y="274" font-size="16" fill="#555">下一个词 y₅ 的对应点也被拉回一格（对应 x₄）——长输出的账，顺延到后面每个词。</text>
</svg>
</figure>

回到开头那个例子：

| | AL | DAL | ATD | EVS（金标准） |
|---|---|---|---|---|
| 情形 1（EVS 更快） | 1.2 | 1.84 | 2.4 | 2.3 |
| 情形 2（EVS 更慢） | 0.25 | 1.19 | 3.75 | 3.7 |

只有 ATD 和 EVS 的排序一致，连数值都很接近（2.4 对 2.3，3.75 对 3.7）。

## 和金标准 EVS 有多像

作者自建了一个小数据集（此前这个领域连对比指标的数据集都没有）：MuST-C 英日测试集前 30 句，3 种方法、6 个配置共 180 句，算出每句的平均 EVS，再看各指标与 EVS 的相关性（Spearman ρ，越接近 1 越一致）。结果：**在所有不用词对齐的指标中，ATD 相关性最高**，ρ 在 0.78–0.86 之间，逼近用了全套对齐流程的自动 EVS（0.84–0.90）；只看开始时刻的 Start Offset 在一项条件下只剩 0.103，基本失效。文本→文本里 ATD 同样第一（单句 0.651，AL 0.568）。

还有一个发现：在 IWSLT 的英→德系统上，只把评分从 AL 换成 ATD，MU 和 ICLP 的延迟就明显变大——它们在低延迟时偷偷**过度翻译**，多译的字在 ATD 的账上全要付账。

## 局限

ATD 也有保留：它判断词与词的对应只是**简化假设**，不保证语义对应；**怎么切分 token 影响很大**，日语按单字符算时它一度被 DAL 反超（0.601 对 0.634）；EVS 数据集是自建小样本（实际可用 142–149 条）。

**创新点**：不用词对齐、不用转写，只靠每个 token 的结束时刻加一笔顺延的欠账，就能逼近金标准 EVS 的判断——此前达到这种一致程度的自动 EVS，要跑一整套昂贵的对齐流程。ATD 等于把"贴合听众感受"这件事，做成了日常算得起的指标。

## 结尾

AL 的问题不是算错了，而是**量的东西不对**：它量"开口的早晚"，用户感受的却是"等到完整意思的时长"。ATD 的修法朴素得惊人——按结束时刻算账，再让长输出的欠账顺延——却让自动指标第一次和金标准 EVS 高度一致，而且便宜到可以日常使用。下一篇我们把这几把尺子放在一起做一次大体检。

## 参考文献

- Kano, Y., Sudoh, K., & Nakamura, S. (2023). Average Token Delay: A Duration-aware Latency Metric for Simultaneous Translation. arXiv:2311.14353 [cs.CL].（扩展版；会议版：Average Token Delay: A Latency Metric for Simultaneous Translation. *Proc. INTERSPEECH 2023*, 4469–4473.）
- Ma, M., Huang, L., Xiong, H., et al. (2019). STACL: Simultaneous Translation with Implicit Anticipation and Controllable Latency using Prefix-to-Prefix Framework. *Proceedings of ACL 2019*, 3025–3036.（AL 与 wait-k 出处）
- Arivazhagan, N., Cherry, C., Macherey, W., et al. (2019). Monotonic Infinite Lookback Attention for Simultaneous Machine Translation. *Proceedings of ACL 2019*.（DAL 出处，据本文引用）
- Cho, K., & Esipova, M. (2016). Can Neural Machine Translation Do Simultaneous Translation? arXiv:1606.02012.（AP 出处）
- Ma, X., Dousti, M. J., Wang, C., Gu, J., & Pino, J. (2020). SimulEval: An Evaluation Toolkit for Simultaneous Translation. *EMNLP 2020 System Demonstrations*, 144–150.（ATD 已实现于该工具包）
