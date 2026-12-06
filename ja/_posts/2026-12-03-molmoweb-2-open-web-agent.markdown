---
layout: post
lng_pair: id_20261203_molmoweb2
title: "無料のAIはClaudeより上手にウェブを使えるのか"
author: OpenSI-Labs
category: AIエージェント
tags: [MolmoWeb 2, ウェブエージェント, Ai2, 強化学習, Qwen3.5]
date: 2026-12-03 05:00:00 -0800
img: /assets/img/posts/2026-12-03-molmoweb-2-open-web-agent.png
---

## おつかいのテスト

「シアトルでレストランを2軒、土曜夜7時に4人分。料理と値段と評価を比べて」

Ai2 の例題だ。検索し、タブを開き、比べる。

12月2日 Ai2 は MolmoWeb 2 を発表。ウェブを「見て使う」視覚型エージェントで、2つのテストで Claude を上回った。40億、90億、270億パラメータ。Qwen3.5 が土台で、すべて公開、Apache 2.0。

## 人と同じ目で見る

MolmoWeb 2 が見るのはピクセルだけ。スクリーンショットを見て次を決める。裏側のコードは読まない。代償は画像からボタンを探すことだ。

## まず見て、次に練習

訓練は3段階、最後が要点だ。まず2段階の教師あり学習。MolmoWebMix 2、約3.4万件の記録。

そして強化学習。実際のサイトで試し、判定役（GPT-6 Luna）が成否を採点する。非同期で回し、1ステップ約3倍速。判定役は全体を1回で評価する。

見ているだけでは動きだけ。練習してこそ使いどころがわかる。

<figure>
<svg viewBox="0 0 680 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig1-title fig1-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig1-title">3段階で学ぶ：まず見て、次に練習</title>
<desc id="fig1-desc">約34,000件の閲覧セッションを使った2段階の教師あり学習のあと、実際のウェブサイトで強化学習を行い、判定役が各試行を採点する。</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">3段階で学ぶ：まず見て、次に練習</text>
<rect x="15" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="115" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">1 · 教師あり学習</text>
<text x="115" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">動きを覚える</text>
<text x="115" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">約34,000件の閲覧記録</text>
<text x="115" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">デモをまねて学ぶ</text>
<rect x="240" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="340" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">2 · 教師あり学習</text>
<text x="340" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">難しい課題と断り方</text>
<text x="340" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">複数サイトの課題、拒否の例</text>
<text x="340" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">GLM-5.3-Flash が先生</text>
<rect x="465" y="60" width="200" height="130" rx="10" fill="#1a1a2e"/>
<text x="565" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">3 · 強化学習</text>
<text x="565" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">実際のサイトで練習</text>
<text x="565" y="150" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">判定役が各試行を採点</text>
<text x="565" y="172" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">非同期：約3倍速く</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="40" y="220" width="600" height="56" rx="10" fill="#f4f1ea" stroke="#dddddd" stroke-width="1.5"/>
<text x="340" y="255" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">まねは動きを教え、練習は使いどころを教える。</text>
<text x="340" y="300" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">1ステップ1ループ：スクリーンショット → 行動 → 判定。</text>
</svg>
<figcaption>まず見て、次に練習する。2段階の教師あり学習のあと、実際のウェブサイトで強化学習。</figcaption>
</figure>

## 数字と注釈

270億モデル。Online-Mind2Web は64.8%から75.3%へ。Odysseys は37.8%から46.0%へ。Claude の44.5%を上回った。40億モデルでも60.3%。

注釈が必要だ。スコアはすべて Ai2 自身の測定。判定役の GPT-6 Luna はクローズドで、訓練の報酬も同じモデルが出した。再測定では Fara1.5-27B は57.0%。マイクロソフト報告は72.3%。

「この2指標、この判定役のもとで」と読むべきだ。

<figure>
<svg viewBox="0 0 680 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig2-title fig2-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig2-title">Online-Mind2Web：課題の成功率</title>
<desc id="fig2-desc">MolmoWeb 2 27B は75.3%、GLM-5.3-Flash の70.7%、Claude Opus 4.6 の65.8%を上回る。4B モデルは60.3%、Qwen3.5 ベースは41.4%。</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Online-Mind2Web：課題の成功率</text>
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
<text x="30" y="280" font-size="15" fill="#333333" font-family="sans-serif">Qwen3.5-27B ベース</text>
<rect x="210" y="262" width="219" height="30" rx="5" fill="#c9cdd4"/>
<text x="440" y="283" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">41.4%</text>
<text x="340" y="330" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">Ai2 自身の測定。判定役は GPT-6 Luna。訓練だけで約10ポイント伸びた。</text>
</svg>
<figcaption>27B モデルはこのテストで Claude Opus 4.6 を上回った。4B モデルもそう遠くない。</figcaption>
</figure>

## 意外な数字は安全性

面白いのはベンチマークではない。動けるエージェントには、動かない力も要る。Ai2 は断る例を4,000件追加しただけ。拒否率は61.9%から95.5%へ。

その数字は保たれた。強化学習は無害な課題の達成にしか報酬を与えなかったのに、最終モデルは95.5%を断った。少量で十分だった。

## なぜ重要か

モデルも強いが、レシピこそ本題。優秀なエージェントは多くがクローズドだった。MolmoWeb 2 は方法をすべて公開した。どのチームも自分のサイト向けに専門エージェントを訓練できる。

差は公開レシピをまねて縮まる。まず動きを教え、実際のウェブで練習させ、練習の前に「ノー」を教える。

## 討論

自分のパソコンで動く無料エージェントが旗艦モデルと同じなら、払うお金は何のためだろう。モデルのためか、約束のためか。

## 参考文献

Allen Institute for AI. "Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning." Hugging Face blog, 2 December 2026. https://huggingface.co/blog/allenai/molmoweb2

Allen Institute for AI. MolmoWeb 2 technical report, December 2026 (linked from the Hugging Face announcement above).

"Ai2 Releases Open MolmoWeb 2 Web Agents." Wisevoter, 3 December 2026. https://wisevoter.com/world/2026/12/03/ai2-releases-open-molmoweb-2-web-agents

"Ai2 Releases MolmoWeb2 Web Agent, but Closed OpenAI Judge Grades Its 75.3% Score." TechTimes, 3 December 2026. https://www.techtimes.com/articles/332113/20261203/ai2-releases-open-molmoweb2-web-agent-closed-openai-judge-grades-its-753-score.htm
