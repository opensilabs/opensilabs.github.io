---
layout: post
lng_pair: id_20261208_rfdpoly
title: "AIが、存在しなかったRNAを設計し始めた"
author: OpenSI-Labs
category: 科学のためのAI
tags: [RFDpoly, NA-MPNN, RNA design, David Baker, Nature Methods]
date: 2026-12-08 05:00:00 -0800
img: /assets/img/posts/2026-12-08-rfdpoly-rna-design.png
---

## タンパク質からRNAへ

David Bakerは存在しないタンパク質の設計で2024年のノーベル化学賞を受けた。12月7日、ワシントン大学の研究所は同じ技をRNAで実現したと発表した。『Nature Methods』の2本の論文は、新しいRNAの形を発明するAIと、分子が実際にその形に折り畳まれる実験を報告している。

「これまで存在しなかったRNA構造やタンパク質―RNA複合体を作れる」とBakerは言う。比喩ではない。設計されたRNAの折り畳みの一つは、既知の全RNA構造と照合しても近いものがなかった。

## まず形、次に文字

RNAの設計は2段階だ。まず三次元の形、次にA・U・G・Cの並びがいる。その並びが自力でその形に折り畳まなければ、分子は崩れてしまう。

拡散モデルのRFDpolyが形を発明する。ノイズから出発し、対になる部分などの指示に従い、RNA・DNA・タンパク質の骨格へ鮮明にしていく。NA-MPNNが骨格を読み文字を選ぶ。残基も塩基も一つの幾何グラフで扱う。

<figure>
<svg viewBox="0 0 680 300" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">まず形、次に文字</text>
<rect x="15" y="65" width="200" height="125" rx="10" fill="#2e6fb0"/>
<text x="115" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">RFDpoly</text>
<text x="115" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">三次元の形を発明</text>
<text x="115" y="163" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">RNA・DNA・タンパク質</text>
<rect x="240" y="65" width="200" height="125" rx="10" fill="#c0392b"/>
<text x="340" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">NA-MPNN</text>
<text x="340" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">文字を選ぶ</text>
<text x="340" y="163" text-anchor="middle" font-size="14" fill="#f5d6d0" font-family="sans-serif">A · U · G · C</text>
<rect x="465" y="65" width="200" height="125" rx="10" fill="#1a1a2e"/>
<text x="565" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">実験で検証</text>
<text x="565" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">SHAPE-seq · cryo-EM</text>
<text x="565" y="163" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">42 / 50</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="90" y="220" width="500" height="48" rx="10" fill="#f4f1ea" stroke="#dddddd"/>
<text x="340" y="250" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">まず形を決め、次にそこへ折り畳まれる配列を探す。</text>
</svg>
<figcaption>まず形を決め、次にそこへ折り畳まれる配列を探す。</figcaption>
</figure>

RNAは柔らかく事例も少ない。2025年1月時点でRNAを含む構造は約9,000件、タンパク質は235,000件だった。従来は平面的な模様や硬い折り紙が中心で、RFDpolyは天然RNAの曲がったらせんや特殊な接触を学び、その先へ進める。

## 実験室での確認

チームは分子を実際に作った。SHAPE-seqで調べたRNA設計50件中42件が目標模様と一致した。一つはクライオ電子顕微鏡で6.6オングストロームの再構成が得られ、全体の折り畳みが設計と一致した。タンパク質―DNA複合体の結晶構造もモデルから1.76オングストロームしかずれていなかった。

<figure>
<svg viewBox="0 0 680 260" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">設計どおり折り畳まれたRNA</text>
<text x="30" y="95" font-size="15" fill="#333333" font-family="sans-serif">調べたコンパクト設計50件</text>
<rect x="30" y="112" width="504" height="36" rx="6" fill="#2e6fb0"/>
<rect x="534" y="112" width="96" height="36" rx="6" fill="#d9dee6"/>
<text x="282" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">42</text>
<text x="582" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#555555" font-family="sans-serif">8</text>
<text x="340" y="190" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">50件中42件がSHAPE-seqで目標模様と一致。</text>
</svg>
<figcaption>50件中42件がSHAPE-seqで目標模様と一致。</figcaption>
</figure>

## なぜ重要か

用途はRNA医薬や分子センサーだ。深い意味は、形が機能を決める世界でAIが自然界の試していない形を提案できるようになったことだ。RNAは読まれる情報から、設計できる材料になった。「提案し、作り、測る」循環が使える。

限界もある。設計できたのは構造で、まだ機能ではない。RNA構造予測もタンパク質より不正確だ。それでも50件中42件は偶然ではない。動く工程ができたのだ。

## 議論

AIが自然界にないRNAの形を発明できるようになった今、まず目指すべきはどちらか。ゼロから設計するRNA医薬か、細胞の中で感知して応答するRNA機械か。

## 参考文献

Favor, A., Quijano, R., Chernova, E., et al. "De novo design of RNA and nucleoprotein complexes." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03340-2

Kubaney, A., Favor, A., et al. "Nucleic acid sequence design and protein–DNA specificity prediction with NA-MPNN." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03313-5

Stiffler, L. "From proteins to RNA: Nobel laureate David Baker's UW institute expands its AI design toolkit." *GeekWire*, 7 December 2026. https://www.geekwire.com/2026/from-proteins-to-rna-nobel-laureate-david-bakers-uw-institute-expands-its-ai-design-toolkit/
