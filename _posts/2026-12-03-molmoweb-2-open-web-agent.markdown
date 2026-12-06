---
layout: post
lng_pair: id_20261203_molmoweb2
title: "Can a Free AI Browse the Web Better Than Claude?"
author: OpenSI-Labs
category: AI Agents
tags: [MolmoWeb 2, web agents, Ai2, reinforcement learning, Qwen3.5]
date: 2026-12-03 05:00:00 -0800
img: /assets/img/posts/2026-12-03-molmoweb-2-open-web-agent.png
---

## The errand test

"Find two restaurants in Capitol Hill, Seattle, with a table for four on Saturday at 7 p.m. — and compare their cuisines, prices and ratings."

That is Ai2's own example. It is the kind of errand a person does without thinking: search, open tabs, compare, and remember the original request throughout. Doing it well takes dozens of clicks, and every extra step is another chance to get lost.

On 2 December, Ai2 released MolmoWeb 2, a family of visual web agents that does this kind of work — and, on two standard tests, beats Anthropic's flagship Claude Opus 4.6. Three sizes — 4, 9 and 27 billion parameters — built on Alibaba's open Qwen3.5, and everything is public: weights, data, code, evaluation harness and report, under the Apache 2.0 licence. The smallest runs on one high-end consumer GPU.

## Seeing the web the way you do

MolmoWeb 2 works from pixels alone. It looks at a screenshot — a 1280×720 view — and decides the next action: click here, type there, scroll down. It never reads the page's underlying code, the DOM tree that tells a program where every button sits. So it works on any website, even unprepared ones. The price: finding a button in a picture is harder than looking it up in a list.

## First watch, then practise

The interesting part is how it learned: three stages, and the last one is the point of the release.

First, two rounds of supervised training — learning by imitation. Ai2 built MolmoWebMix 2, about 34,000 recorded browsing sessions, and taught the model the moves: more websites, harder tasks (failed ones revisited with GLM-5.3-Flash as teacher), jobs spanning several sites, and requests it should refuse.

Then came reinforcement learning — learning by doing. Instead of copying demonstrations, the agent tried tasks on live websites itself, scored by a model judge on whether it finished the job. Live-web training is awkward: pages load slowly, tasks vary wildly in length. Ai2 ran sessions asynchronously — learning from finished attempts while other browser windows still work — making each step about three times faster. And its judge grades a whole session in one call, not one per screenshot as most judges do.

The difference between a student who has only watched a teacher and one who has practised: imitation teaches the moves; practice teaches when to use them.

<figure>
<svg viewBox="0 0 680 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig1-title fig1-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig1-title">Three stages: watch, then practise</title>
<desc id="fig1-desc">Two supervised stages on 34,000 browsing sessions, then reinforcement learning on live websites with a judge scoring each attempt.</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Three stages: watch, then practise</text>
<rect x="15" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="115" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">1 · Supervised</text>
<text x="115" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Learn the moves</text>
<text x="115" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">34,000 browsing sessions</text>
<text x="115" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">recorded demonstrations</text>
<rect x="240" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="340" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">2 · Supervised</text>
<text x="340" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Harder tasks + saying no</text>
<text x="340" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">multi-site jobs, refusals</text>
<text x="340" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">GLM-5.3-Flash as teacher</text>
<rect x="465" y="60" width="200" height="130" rx="10" fill="#1a1a2e"/>
<text x="565" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">3 · Reinforcement</text>
<text x="565" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Practise on live sites</text>
<text x="565" y="150" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">judge scores each attempt</text>
<text x="565" y="172" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">async: ~3× faster steps</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="40" y="220" width="600" height="56" rx="10" fill="#f4f1ea" stroke="#dddddd" stroke-width="1.5"/>
<text x="340" y="255" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">Imitation teaches the moves. Practice teaches when to use them.</text>
<text x="340" y="300" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">One loop per step: screenshot → action → judge.</text>
</svg>
<figcaption>Watch first, then practise: two supervised stages, then reinforcement learning on live websites.</figcaption>
</figure>

## The numbers — and the asterisk

For the 27-billion model, the practice paid off. On Online-Mind2Web, live-website tasks, success rose from 64.8% after supervised training alone to 75.3% after reinforcement learning. On Odysseys, longer multi-step workflows, perfect completions rose from 37.8% to 46.0% — ahead of Claude Opus 4.6's 44.5%. On WebVoyager, everyday live-site tasks, it scored 94.2%, just behind GLM-5.3-Flash at 95.4%. Even the 4-billion model — 16 to 24 gigabytes of GPU memory — reached 60.3%.

The headline comparison deserves its asterisk, and Ai2 prints it itself. All of these scores are its own runs, on the live web, where pages change and judging methods differ. The judge awarding the 75.3% is GPT-6 Luna, a closed OpenAI model — the same model that supplied the reward in training. Ai2's own re-run of Microsoft's Fara1.5-27B came out at 57.0%, against the 72.3% Microsoft reports. So read the ranking as "ahead of Claude on these two measures, under this judge", not as a final verdict. What the numbers prove cleanly is the training effect: the same model gained ten points.

<figure>
<svg viewBox="0 0 680 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig2-title fig2-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig2-title">Online-Mind2Web: task success</title>
<desc id="fig2-desc">MolmoWeb 2 27B at 75.3 percent, ahead of GLM-5.3-Flash at 70.7 and Claude Opus 4.6 at 65.8; the 4B model reaches 60.3 and the Qwen3.5 base 41.4.</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Online-Mind2Web: task success</text>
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
<text x="30" y="280" font-size="15" fill="#333333" font-family="sans-serif">Qwen3.5-27B base</text>
<rect x="210" y="262" width="219" height="30" rx="5" fill="#c9cdd4"/>
<text x="440" y="283" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">41.4%</text>
<text x="340" y="330" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">Ai2's own runs; GPT-6 Luna judge. Training alone adds ~10 points.</text>
</svg>
<figcaption>The 27B model leads Claude Opus 4.6 on this test — and the 4B model is not far behind.</figcaption>
</figure>

## The safety result is the surprise

The most interesting number is not a benchmark score. Agents that act alone must know when not to act — fraud, misinformation, worse. Ai2 added just 4,000 one-step examples of refusing harmful requests to supervised training. The 27-billion model's refusal rate on WebTailBench-Refusals jumped from 61.9% to 95.5%.

Then the surprise: it stayed there. Reinforcement learning rewarded only completing harmless tasks — never safe behaviour — yet the finished model still refused 95.5% of harmful requests. A little safety training, taught before practice began, survived optimisation that never once paid it to be safe.

That cuts against a common assumption: safety is a heavy tax, needing huge datasets and constant policing, and training that rewards only results will wash it away. Here, a small, deliberate dose stuck. It also shows why safety must be measured separately from task success: a model can get better at finishing jobs while silently getting worse at refusing the wrong ones — only a separate test catches it.

## Why it matters

The model is strong, but the recipe is the story. Web agents are becoming how people use software — not by learning menus, but by telling an agent what they want. Until now the capable ones were mostly closed: you could use them, not study, adapt or run them yourself. MolmoWeb 2 publishes the whole method, so any team can train a specialist agent for its own sites and workflows, and run it where its data stays private — Ai2 ships a Chrome extension that routes browsing data only to a GPU server the user controls.

The gap between open and closed web agents may now close the way open source usually closes gaps: not by out-spending the leaders, but by copying a published recipe and improving it in the open. The practical lesson for other labs: teach the moves first, then let the agent practise on the live web — and teach it when to say no before practice starts, because a lesson learned early survives.

## Discussion

If a free agent running on your own computer can browse as well as a flagship model, what are you still paying the flagship for — the model itself, or the promise that it will behave?

## References

Allen Institute for AI. "Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning." Hugging Face blog, 2 December 2026. https://huggingface.co/blog/allenai/molmoweb2

Allen Institute for AI. MolmoWeb 2 technical report, December 2026 (linked from the Hugging Face announcement above).

"Ai2 Releases Open MolmoWeb 2 Web Agents." Wisevoter, 3 December 2026. https://wisevoter.com/world/2026/12/03/ai2-releases-open-molmoweb-2-web-agents

"Ai2 Releases MolmoWeb2 Web Agent, but Closed OpenAI Judge Grades Its 75.3% Score." TechTimes, 3 December 2026. https://www.techtimes.com/articles/332113/20261203/ai2-releases-open-molmoweb2-web-agent-closed-openai-judge-grades-its-753-score.htm
