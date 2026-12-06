---
layout: post
lng_pair: id_20261203_betterlate
title: "“同传”大体检：72% 的译词，是在话说完之后才蹦出来的"
author: OpenSI-Labs
category: 机器翻译
tags: [YAAL, 同步语音翻译, SimulST, 延迟指标, IWSLT, 元评估]
date: 2026-12-03 00:00:00 -0800
img: /assets/img/posts/2026-12-03-better-late-than-never.png
---

## 摘要

同传比赛有个怪事：同一批系统，换一把延迟尺子，名次就全变。这篇论文给现有尺子做了一次体检。结果，老尺子给两个系统排名，三次里约有一次和真实延迟相反；问题最大的来源不是公式，而是测试录音的切法——在高延迟系统里，72% 的译词其实是在说话人闭嘴之后才补出来的。作者只改了老尺子 AL 的一个小地方，新尺子 YAAL 的排名准确率就从 0.66 升到 0.96。

这是同传延迟系列的第三篇。前两篇里，[SimulEval](/zh/2026-12-01-simuleval) 给了 AP、AL、DAL 三把尺子，[ATD](/zh/2026-12-02-average-token-delay) 又补了一把按时长算的。一个更基本的问题浮上来了：**这些尺子本身，准吗？**导火索是 IWSLT 2023 比赛：同一批系统，用五种官方指标排出五种不同的名次。这篇 2025 年的论文做的就是一次**元评估**（对评估方法本身的评估）：排名打架的主要原因不在公式，而在**测试音频是怎么切分的**。

**原论文**：Polák, P., Papi, S., Bentivogli, L., & Bojar, O. (2025). *Better Late Than Never: Evaluation of Latency Metrics for Simultaneous Speech-to-Text Translation*. arXiv:2509.17349 [cs.CL]（2025 年 9 月 22 日，v1）。作者来自布拉格查理大学与意大利 FBK 研究所。本文是对这篇论文的通俗解读（修订版 v2 的情况见文末说明）。

## 短格式评测：先把录音切成小段

目前主流的评测方式叫**短格式**：把测试录音按句子预先切成几秒钟的小段，逐段喂给系统，边听边译，段一结束就把译文收齐算分。

问题出在"切"和"收"上。切，是提前切好的，质量高得不真实，论文称之为**预言机切分**；真实场景里系统得自己判断一句话说完没有。收，更要命：一段音频播完时译文往往还没写完，模拟器会要求系统把剩下的**一次性补齐，而且不计任何额外延迟**。这些在结束信号之后被"瞬间"吐出的词，叫**尾词**——在高延迟系统里，将近四分之三的"同步翻译"，其实发生在说话人已经闭嘴之后：

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="330" viewBox="0 0 760 330" role="img">
<text x="380" y="28" text-anchor="middle" font-size="20" font-weight="bold">尾词占比：话说完之后才生成的译词（所有系统平均）</text>
<g font-size="16">
<text x="200" y="102" text-anchor="end">延迟 1–2 秒的系统</text>
<rect x="210" y="82" width="197" height="34" fill="#5b8db8"/>
<text x="417" y="105">41%</text>
<text x="200" y="162" text-anchor="end">延迟 2–3 秒的系统</text>
<rect x="210" y="142" width="235" height="34" fill="#5b8db8"/>
<text x="455" y="165">49%</text>
<text x="200" y="222" text-anchor="end">延迟 3–4 秒的系统</text>
<rect x="210" y="202" width="302" height="34" fill="#c48a5b"/>
<text x="522" y="225">63%</text>
<text x="200" y="282" text-anchor="end">延迟 4–5 秒的系统</text>
<rect x="210" y="262" width="346" height="34" fill="#dc2626"/>
<text x="566" y="285">72%</text>
</g>
<text x="210" y="322" font-size="16" fill="#555">论文表 2：延迟越高的系统，"同传"里事后补完的成分越大。</text>
</svg>
</figure>

## 尾词怎样坑每一把尺子

现有指标按"尾词算不算"分两派，各有各的坑。**全算派（AP、DAL、ATD）**：尾词瞬间吐出，延迟只能记成整段长度，可系统明明是被模拟器"赦免"了这段等待；DAL 试图把尾词摊开来算，尾词一多就显著高估。**截断派（AL、LAAL）**：只算到截断点为止，尾词不算；但截断点被预言机切分污染，位置系统性偏移。**切分方式先改变了系统的行为，再污染了每把尺子的读数。**

## 先造一把"真尺子"：True Latency

作者定义了 **True Latency（真实延迟）**：用户平均要等多久，一条源信息才出现在译文里。做法是把每个译词和对应的源词对齐，用译词的发出时刻减去对应源词中最后一个说完的时刻，再取平均；只统计**同传进行期间生成**的词。这只是真实延迟的"自动近似"，作者称之为**银标**。体检方法很朴素：**成对比较**——任意两个系统，看某把尺子的排名和 True Latency 是否一致，一致的比例就是"准确率"（短格式共 5326 对）。

## 大体检结果：老尺子集体不及格

<figure>
<svg xmlns="http://www.w3.org/2000/svg" width="760" height="400" viewBox="0 0 760 400" role="img">
<text x="380" y="28" text-anchor="middle" font-size="20" font-weight="bold">各指标与 True Latency 排名的一致率（短格式，全部系统对）</text>
<g font-size="16">
<text x="160" y="90" text-anchor="end">YAAL（本文）</text>
<rect x="170" y="70" width="461" height="30" fill="#2563eb"/>
<text x="641" y="92" font-weight="bold">0.96</text>
<text x="160" y="138" text-anchor="end">AP</text>
<rect x="170" y="118" width="355" height="30" fill="#9db8dd"/>
<text x="535" y="140">0.74</text>
<text x="160" y="186" text-anchor="end">LAAL</text>
<rect x="170" y="166" width="331" height="30" fill="#b9c4d0"/>
<text x="511" y="188">0.69</text>
<text x="160" y="234" text-anchor="end">AL</text>
<rect x="170" y="214" width="317" height="30" fill="#b9c4d0"/>
<text x="497" y="236">0.66</text>
<text x="160" y="282" text-anchor="end">DAL</text>
<rect x="170" y="262" width="283" height="30" fill="#b9c4d0"/>
<text x="463" y="284">0.59</text>
<text x="160" y="330" text-anchor="end">ATD</text>
<rect x="170" y="310" width="269" height="30" fill="#b9c4d0"/>
<text x="449" y="332">0.56</text>
</g>
<text x="170" y="372" font-size="16" fill="#555">N = 5326 对系统，论文表 1。本文提出的 YAAL 领先第二名 22 个百分点以上。</text>
</svg>
</figure>

- 最常用的 **AL 只有 0.66**——给两个系统排名，三次里有一次和真实延迟相反。DAL 0.59，ATD 只有 0.56。
- 最老的 **AP 反而是老尺子第一（0.74）**，但把"退化策略"系统剔除后重算，AP 立刻垫底（0.85），其余都在 0.92 以上，YAAL 达 0.98——AP 的名次是被测系统的构成送的。所谓退化策略，是有些系统开头抢着输出几个词，大部分翻译却憋到结束信号才随尾词一泻而出，本质上是套着同传外壳的离线系统。

## YAAL：只改了一个截断点

修正版指标有个自嘲的名字：**YAAL**（Yet Another Average Lagging，"又一个平均延迟"）。它没发明新数学，只改了 AL 的一处定义——算到哪个词为止。AL 算到"输入结束那一刻发出的第一个词"为止、且包含那个词；YAAL 只算**严格在输入结束之前**发出的词，截断词和尾词全部排除。与 DAL、ATD 想办法**修正**尾词延迟相反，YAAL 干脆宣布**尾词根本不属于同传**。就改这一处，准确率从 0.66–0.69 拉到 0.96——问题从来不在公式，而在**算到哪个词为止**。

## 作者的建议，和论文的局限

建议很明确：短格式**改用 YAAL**；**优先长格式评测**——短格式的两个原罪是结构性的，YAAL 只能缓解。长格式必须把系统输出按参考译文**重切分**再算分，重切分工具很关键：作者的 SoftSegmenter 用带延迟的软对齐，只换这一个工具，StreamLAAL 的准确率就从 86.4% 升到 94.0%，LongYAAL 达 0.95。局限：元评估依赖参考译文和转写，低资源语言未必玩得起，结论外推需谨慎。

**创新点**：这篇论文的贡献不在新公式，而在诊断方法——它先定义了一个能自动计算的"真实延迟"银标，再证明各指标排名打架的根源是评测的切分方式和尾词处理，而不是公式本身；开出的药方 YAAL，也只是把 AL 的截断点挪了一个词。

## 结尾

三篇连起来是一条"尺子进化史"：SimulEval 把尺子造出来（2020），ATD 发现最常用的那把量错了东西（2023），这篇证明——就算尺子没错，**考试的组织方式**也能让所有尺子一起失真（2025）。最扎心的数字不是 0.96，而是 72%：我们以为在测"同步"，测到的却大半是"事后补完"。

（版本说明：本文数字以 arXiv v1 为准；修订版 v2 中 YAAL 准确率为 98%。）

## 参考文献

- Polák, P., Papi, S., Bentivogli, L., & Bojar, O. (2025). Better Late Than Never: Evaluation of Latency Metrics for Simultaneous Speech-to-Text Translation. arXiv:2509.17349 [cs.CL]. 代码（修订版给出）：OmniSTEval，https://github.com/pe-trik/OmniSTEval
- Ma, M., Huang, L., Xiong, H., et al. (2019). STACL: Simultaneous Translation with Implicit Anticipation and Controllable Latency using Prefix-to-Prefix Framework. *Proceedings of ACL 2019*, 3025–3036.（AL 出处）
- Ma, X., Dousti, M. J., Wang, C., Gu, J., & Pino, J. (2020). SimulEval: An Evaluation Toolkit for Simultaneous Translation. *EMNLP 2020 System Demonstrations*, 144–150.（AL 的语音改版与短格式模拟环境）
- Cherry, C., & Foster, G. (2019). Thinking Slow about Latency Evaluation for Simultaneous Machine Translation. arXiv:1906.00048.（DAL 出处）
- Kano, Y., Sudoh, K., & Nakamura, S. (2023). Average Token Delay: A Latency Metric for Simultaneous Translation. *Proc. INTERSPEECH 2023*, 4469–4473；扩展版 arXiv:2311.14353.（ATD 出处）
- Cho, K., & Esipova, M. (2016). Can Neural Machine Translation Do Simultaneous Translation? arXiv:1606.02012.（AP 出处）
