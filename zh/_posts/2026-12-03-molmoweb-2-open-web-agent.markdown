---
layout: post
lng_pair: id_20261203_molmoweb2
title: "免费 AI 上网，比 Claude 还厉害？"
author: OpenSI-Labs
category: AI 智能体
tags: [MolmoWeb 2, 网页智能体, Ai2, 强化学习, Qwen3.5]
date: 2026-12-03 05:00:00 -0800
img: /assets/img/posts/2026-12-03-molmoweb-2-open-web-agent.png
---

## 跑腿测试

"在西雅图找两家餐厅，周六晚七点，四个人，比较菜系、价格、评分。"

Ai2 的例题：搜索、开标签页、比较，还记着最初的要求。几十次点击，多一步多一次迷路。

12 月 2 日 Ai2 发布 MolmoWeb 2：会"看网页办事"的视觉智能体，两项测试胜过 Claude Opus 4.6。40 亿、90 亿、270 亿参数，基于阿里开源 Qwen3.5，全公开，Apache 2.0。

## 只看像素

MolmoWeb 2 只看截图（1280×720）再决定下一步：点、输、滚。不读底层代码，任何网站都能用。代价：图里找按钮比查表难。

## 先看，再练

训练分三步，关键在最后一步。先两轮有监督训练：MolmoWebMix 2 约 3.4 万条轨迹——网站更多、任务更难，还有"该拒绝"的例子。

然后强化学习：在真实网站上尝试，裁判 GPT-6 Luna 判成败。加载慢、耗时不一，Ai2 用异步学习——边学边让别的窗口继续干——每步快约三倍；裁判一次调用评完整次浏览。

只看演示学会招式；真练过才会何时用招。

<figure>
<svg viewBox="0 0 680 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig1-title fig1-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig1-title">三步学会上网：先看，再练</title>
<desc id="fig1-desc">两轮有监督训练用了约 34,000 条浏览轨迹，随后在真实网站上做强化学习，裁判为每次尝试打分。</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">三步学会上网：先看，再练</text>
<rect x="15" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="115" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">1 · 有监督学习</text>
<text x="115" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">学会招式</text>
<text x="115" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">约 34,000 条浏览轨迹</text>
<text x="115" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">照着演示学</text>
<rect x="240" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="340" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">2 · 有监督学习</text>
<text x="340" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">更难的任务 + 学会拒绝</text>
<text x="340" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">跨网站任务、拒答例子</text>
<text x="340" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">GLM-5.3-Flash 当老师</text>
<rect x="465" y="60" width="200" height="130" rx="10" fill="#1a1a2e"/>
<text x="565" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">3 · 强化学习</text>
<text x="565" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">在真实网站上练</text>
<text x="565" y="150" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">裁判给每次尝试打分</text>
<text x="565" y="172" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">异步：每步快约 3 倍</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="40" y="220" width="600" height="56" rx="10" fill="#f4f1ea" stroke="#dddddd" stroke-width="1.5"/>
<text x="340" y="255" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">模仿教会招式，练习教会什么时候用。</text>
<text x="340" y="300" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">每步一个循环：截图 → 行动 → 裁判。</text>
</svg>
<figcaption>先看再练：两轮有监督训练，然后在真实网站上做强化学习。</figcaption>
</figure>

## 数字与星号

270 亿版本：Online-Mind2Web 从 64.8% 升到 75.3%，Odysseys 从 37.8% 升到 46.0%，超过 Claude Opus 4.6 的 44.5%。WebVoyager 94.2%，略低于 GLM；40 亿小模型也达 60.3%。

但要打星号：分数皆 Ai2 自测；裁判 GPT-6 Luna 是闭源模型，训练奖励也出自它。Ai2 重测 Fara1.5-27B 只有 57.0%，微软称 72.3%。正确读法是"这两项、这个裁判之下领先"；干净的结论是训练本身：同一模型练后涨十分。

<figure>
<svg viewBox="0 0 680 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig2-title fig2-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig2-title">Online-Mind2Web：任务成功率</title>
<desc id="fig2-desc">MolmoWeb 2 27B 为 75.3%，高于 GLM-5.3-Flash 的 70.7% 和 Claude Opus 4.6 的 65.8%；4B 模型达到 60.3%，Qwen3.5 基础模型为 41.4%。</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Online-Mind2Web：任务成功率</text>
<text x="30" y="80" font-size="15" fill="#333333" font-family="sans-serif">MolmoWeb 2 · 27B</text>
<rect x="210" y="62" width="399" height="30" rx="5" fill="#2e6fb0"/>
<text x="620" y="83" font-size="15" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">75.3%</text>
<text x="30" y="130" font-size="15" fill="#333333" font-family="sans-serif">GLM-5.3-Flash</text>
<rect x="210" y="112" width="375" height="30" rx="5" fill="#8a97a8"/>
<text x="596" y="133" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">70.7%</text>
<text x="30" y="180" font-size="15" fill="#333333" font-family="sans-serif">Claude Opus 4.6</text>
<rect x="210" y="162" width="349" height="30" rx="5" fill="#8a97a8"/>
<text x="570" y="183" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">65.8%</text>
<text x="30" y="230" font-size="15" fill="#333333" font-family="sans-serif">MolmoWeb 2 · 4B</text>
<rect x="210" y="212" width="320" height="30" rx="5" fill="#2e6fb0"/>
<text x="541" y="233" font-size="15" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">60.3%</text>
<text x="30" y="280" font-size="15" fill="#333333" font-family="sans-serif">Qwen3.5-27B 基础模型</text>
<rect x="210" y="262" width="219" height="30" rx="5" fill="#c9cdd4"/>
<text x="440" y="283" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">41.4%</text>
<text x="340" y="330" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">Ai2 自测结果；裁判为 GPT-6 Luna。单是训练就带来约 10 个百分点。</text>
</svg>
<figcaption>27B 模型在这项测试上领先 Claude Opus 4.6，4B 小模型也不差。</figcaption>
</figure>

## 安全是意外

最有意思的不是基准分。会行动的智能体，得知道何时不行动。Ai2 只加 4,000 条拒答例子，拒答率从 61.9% 跃到 95.5%。

意外：数字保住了。强化学习只奖励做成无害任务，从未奖励安全，拒答率仍是 95.5%。小小一剂、教得及时就够；安全须与任务完成分开测。

## 为什么重要

模型强，配方才是重点。网页智能体正变成人们用软件的方式——说出想要什么，而不是学菜单。此前能干的多是闭源：能用，不能研究、改造、自己跑。MolmoWeb 2 公开整套方法，任何团队都能训练自家网站的专用智能体。

差距靠抄公开配方缩小，不靠多花钱；先教招式，再练，练前先教何时说不。

## 讨论

自己电脑上的免费智能体已与旗舰一样好，你还为旗舰付什么费——为模型，还是为守规矩的承诺？

## 参考文献

Allen Institute for AI. "Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning." Hugging Face blog, 2 December 2026. https://huggingface.co/blog/allenai/molmoweb2

Allen Institute for AI. MolmoWeb 2 technical report, December 2026 (linked from the Hugging Face announcement above).

"Ai2 Releases Open MolmoWeb 2 Web Agents." Wisevoter, 3 December 2026. https://wisevoter.com/world/2026/12/03/ai2-releases-open-molmoweb-2-web-agents

"Ai2 Releases MolmoWeb2 Web Agent, but Closed OpenAI Judge Grades Its 75.3% Score." TechTimes, 3 December 2026. https://www.techtimes.com/articles/332113/20261203/ai2-releases-open-molmoweb2-web-agent-closed-openai-judge-grades-its-753-score.htm
