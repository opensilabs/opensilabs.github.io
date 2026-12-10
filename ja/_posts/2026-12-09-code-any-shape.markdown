---
layout: post
lng_pair: id_20261209_code-any-shape
title: "画像1枚から、編集できる3Dプログラムへ"
author: OpenSI-Labs
category: AIモデル
tags: [Code-Any-Shape, GeoFunc, 3D generation, vision-language model, arXiv]
date: 2026-12-09 05:00:00 -0800
img: /assets/img/posts/2026-12-09-code-any-shape.png
---

## 編集できない彫刻

3Dモデルの多くはメッシュだ。何千もの三角形の表面で、何も覚えていない。椅子のメッシュは脚の場所を知らず、脚を長くするには頂点を手で押すしかない。

コードは覚えている。座面、脚、背もたれの寸法を数字で持つプログラムは、数字を変えれば形が変わる。12月7日、ジョンズ・ホプキンズ大学のZehan ZhengとAlan YuilleらがCode-Any-Shapeを公開した。40億パラメータの視覚言語モデルが画像1枚からそのプログラムを一度で書き、無料の3DソフトBlenderで実行される。

## なぜ難しかったか

従来のシステムは機械CAD部品に限られるか、コードを書き、レンダリングし、画像と比べ、直す循環を繰り返した。効くが、一周ごとに時間と金がかかる。

Code-Any-Shapeは循環を飛ばす。鍵は言語だ。チームは部品から有機的な形まで書ける統一幾何言語GeoFuncを作り、CAS-600Kを組み立てた。画像、3D形状、プログラムの三つ組61万7千組、1万9千800カテゴリ、5分野。約52万1千組は既存データの翻訳、9万6千組はエージェントが書き、全プログラムが実行検証された。モデルは模倣の後、実行された幾何で報酬を与える強化学習で磨かれた。

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">メッシュではなくレシピ</text>
<rect x="15" y="80" width="140" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<rect x="55" y="105" width="60" height="45" fill="none" stroke="#2e6fb0" stroke-width="3"/>
<circle cx="72" cy="120" r="7" fill="#f2b134"/><path d="M55 150 L85 125 L100 140 L115 128 L115 150 Z" fill="#2e6fb0"/>
<text x="85" y="175" text-anchor="middle" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">画像1枚</text>
<text x="168" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="195" y="80" width="140" height="110" rx="10" fill="#2e6fb0"/>
<text x="265" y="125" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Code-Any-</text>
<text x="265" y="150" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Shape 4B</text>
<text x="265" y="175" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">一度で生成</text>
<text x="348" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="375" y="80" width="140" height="110" rx="10" fill="#17365d"/>
<text x="445" y="115" text-anchor="middle" font-size="15" fill="#9fd08a" font-family="monospace">seat(w, d)</text>
<text x="445" y="140" text-anchor="middle" font-size="15" fill="#f2b134" font-family="monospace">leg(h=0.45)</text>
<text x="445" y="165" text-anchor="middle" font-size="15" fill="#ffffff" font-family="monospace">back(angle)</text>
<text x="528" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="555" y="80" width="115" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<path d="M585 150 L625 130 L650 145 L610 165 Z M585 150 L585 175 M610 165 L610 185 M650 145 L650 170 M625 130 L625 105 L650 115 L650 145" fill="none" stroke="#c0392b" stroke-width="3"/>
<text x="612" y="200" text-anchor="middle" font-size="14" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">編集できる3D</text>
<text x="340" y="240" text-anchor="middle" font-size="15" fill="#444444" font-family="sans-serif">数字を変えれば形も変わる。</text>
</svg>
<figcaption>画像がプログラムになる。製品は凍ったメッシュではなくプログラムだ。</figcaption>
</figure>

## 数字と、その注釈

著者のCAS-Bench（27の収集元から抽出した2,000個）で、Code-Any-Shapeは一度で80.7%を解いた。生成表面が参照形状に十分近いという意味だ。Blender Pythonを一度で書く最強モデルは47.5%。遅いエージェントとは同等品質を約200分の1のコストで、外部3ベンチマークでも首位と報告される。

注釈も読もう。査読前のプレプリントで、CAS-Benchは著者自身の試験だ。入力画像は固定角度のテクスチャなしレンダリングで、スマホ写真ではない。復元するのは幾何だけで、質感も素材も、座れるかどうかも分からない。

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">CAS-Benchで解けた形（2,000個）</text>
<text x="20" y="105" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Code-Any-Shape-4B</text>
<rect x="20" y="118" width="484" height="38" rx="6" fill="#2e6fb0"/>
<text x="515" y="144" font-size="18" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">80.7%</text>
<text x="20" y="190" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">最強のフロンティアモデル、一度で</text>
<rect x="20" y="203" width="285" height="38" rx="6" fill="#b0bec5"/>
<text x="316" y="229" font-size="18" font-weight="bold" fill="#546e7a" font-family="sans-serif">47.5%</text>
<text x="340" y="268" text-anchor="middle" font-size="14" fill="#444444" font-family="sans-serif">解けた＝参照表面との距離が0.02未満（著者のベンチマーク）。</text>
</svg>
<figcaption>80.7%。Blender Pythonを一度で書く最強モデルは47.5%。</figcaption>
</figure>

## それでも重要な理由

メッシュは形の写真、プログラムはレシピだ。レシピはテキストのように差分、版管理、検索、組み替えができる。「高く、比率はそのまま」はパラメータ一つの編集になる。進歩が続けば、3D設計のボトルネックは表面の彫刻から意図の表明へ移る。

## 議論

画像1枚が編集できるプログラムになるとき、デザインは誰のものか。撮った人か、作り手か、モデルか。

## 参考文献

Zheng, Z., Cao, W., Wang, C., Wang, X., Xu Fei, E., Xie, J., Liu, Y., Chen, J. and Yuille, A. "Code Any Shape: Feedforward 3D Program Generation from a Single Image." *arXiv preprint* arXiv:2612.11712, 7 December 2026. https://arxiv.org/abs/2612.11712

Zheng, Z. et al. "CAS-600K dataset and CAS-Bench." *Hugging Face*, December 2026. https://huggingface.co/datasets/Dyfcalid/CAS-600K

"Code Any Shape: Feedforward 3D Program Generation from a Single Image." *Hugging Face Papers*, 7 December 2026. https://huggingface.co/papers/2612.11712
