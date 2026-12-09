---
layout: post
lng_pair: id_20261208_rfdpoly
title: "Une IA conçoit des ARN qui n'ont jamais existé"
author: OpenSI-Labs
category: IA pour la science
tags: [RFDpoly, NA-MPNN, RNA design, David Baker, Nature Methods]
date: 2026-12-08 05:00:00 -0800
img: /assets/img/posts/2026-12-08-rfdpoly-rna-design.png
---

## Des protéines à l'ARN

David Baker a reçu le prix Nobel de chimie 2024 pour avoir conçu des protéines qui n'existaient pas dans la nature. Le 7 décembre, son institut à l'université de Washington a annoncé le même exploit pour l'ARN — la molécule qui transporte les instructions génétiques, régule les cellules et accélère des réactions chimiques. Deux articles dans *Nature Methods* décrivent des outils d'IA qui inventent de nouvelles formes d'ARN, et des tests en laboratoire montrant que les molécules se replient bien ainsi.

« Nous pouvons créer des structures d'ARN et des assemblages protéine–ARN qui n'ont jamais existé », a déclaré Baker. Ce n'est pas une métaphore : un repliement d'ARN conçu par l'IA a été comparé à toutes les structures connues, sans équivalent proche.

## La forme d'abord, les lettres ensuite

Concevoir un ARN est un puzzle en deux parties. D'abord une forme en trois dimensions. Ensuite une suite de lettres chimiques — A, U, G et C — qui se repliera d'elle-même dans cette forme. Une erreur dans l'une ou l'autre, et la molécule s'effondre en autre chose.

L'équipe a partagé le puzzle entre deux modèles. RFDpoly, un modèle de diffusion, invente la forme : il part du bruit et le précise peu à peu en un squelette d'ARN, d'ADN ou de protéine, en suivant des consignes comme les parties qui doivent s'apparier. NA-MPNN lit ensuite ce squelette et choisit les lettres, en traitant résidus de protéines et bases d'ADN ou d'ARN comme les nœuds d'un même graphe géométrique.

<figure>
<svg viewBox="0 0 680 300" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">La forme, puis les lettres</text>
<rect x="15" y="65" width="200" height="125" rx="10" fill="#2e6fb0"/>
<text x="115" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">RFDpoly</text>
<text x="115" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Invente la forme 3D</text>
<text x="115" y="163" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">ARN · ADN · protéine</text>
<rect x="240" y="65" width="200" height="125" rx="10" fill="#c0392b"/>
<text x="340" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">NA-MPNN</text>
<text x="340" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Choisit les lettres</text>
<text x="340" y="163" text-anchor="middle" font-size="14" fill="#f5d6d0" font-family="sans-serif">A · U · G · C</text>
<rect x="465" y="65" width="200" height="125" rx="10" fill="#1a1a2e"/>
<text x="565" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">Test en labo</text>
<text x="565" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">SHAPE-seq · cryo-EM</text>
<text x="565" y="163" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">42 / 50</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="90" y="220" width="500" height="48" rx="10" fill="#f4f1ea" stroke="#dddddd"/>
<text x="340" y="250" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">D'abord la forme, puis la séquence qui s'y replie.</text>
</svg>
<figcaption>D'abord la forme, puis la séquence qui s'y replie.</figcaption>
</figure>

Pourquoi était-ce si difficile ? L'ARN est souple, et les exemples sont rares : en janvier 2025, la Protein Data Bank comptait environ 9 000 structures contenant de l'ARN, contre 235 000 pour les protéines. Les anciens designs d'ARN relevaient surtout du motif plat ou de l'origami rigide assemblé de fragments connus. RFDpoly apprend au contraire les hélices courbées, les renflements et les contacts inhabituels des ARN naturels — et peut aller au-delà.

## L'épreuve du laboratoire

Un design à l'écran ne prouve pas grand-chose : l'équipe a donc fabriqué les molécules. Sur 50 designs compacts testés par sondage chimique (SHAPE-seq, qui révèle les parties appariées), 42 correspondaient au motif visé. Pour l'un d'eux, la cryomicroscopie électronique a donné une reconstruction à 6,6 angströms dont le repliement global correspondait au design, hélices entrelacées comprises. Un complexe protéine–ADN conçu de même est allé plus loin : sa structure cristalline ne s'écartait que de 1,76 angström du modèle informatique — presque exacte à l'échelle moléculaire.

<figure>
<svg viewBox="0 0 680 260" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Des ARN repliés comme prévu</text>
<text x="30" y="95" font-size="15" fill="#333333" font-family="sans-serif">50 designs compacts testés</text>
<rect x="30" y="112" width="504" height="36" rx="6" fill="#2e6fb0"/>
<rect x="534" y="112" width="96" height="36" rx="6" fill="#d9dee6"/>
<text x="282" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">42</text>
<text x="582" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#555555" font-family="sans-serif">8</text>
<text x="340" y="190" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">42 sur 50 correspondaient au motif visé en SHAPE-seq.</text>
</svg>
<figcaption>42 sur 50 correspondaient au motif visé en SHAPE-seq.</figcaption>
</figure>

## Pourquoi cela compte

Les usages évidents sont les médicaments à ARN, les capteurs moléculaires et les outils de contrôle des gènes. L'enjeu profond est ailleurs. Le design de protéines a fonctionné parce que la forme détermine la fonction, et que l'IA a appris à proposer des formes que la nature n'avait jamais essayées. L'ARN vient de franchir la même ligne : il cesse d'être seulement un message à lire pour devenir un matériau à concevoir, avec la même boucle — proposer, fabriquer, mesurer — qui a produit de nouvelles enzymes et des vaccins.

Les limites sont réelles. Ce sont des structures conçues, pas encore des fonctions : bien se replier est le ticket d'entrée, pas le travail lui-même. La prédiction de structure d'ARN reste bien moins précise que celle des protéines. Mais 42 sur 50, ce n'est pas un coup de chance. C'est une chaîne qui fonctionne.

## Discussion

Si l'IA peut inventer des formes d'ARN que la nature n'a jamais faites, que faut-il viser d'abord : des médicaments à ARN conçus de zéro, ou des machines à ARN qui détectent et réagissent dans les cellules ?

## Références

Favor, A., Quijano, R., Chernova, E., et al. "De novo design of RNA and nucleoprotein complexes." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03340-2

Kubaney, A., Favor, A., et al. "Nucleic acid sequence design and protein–DNA specificity prediction with NA-MPNN." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03313-5

Stiffler, L. "From proteins to RNA: Nobel laureate David Baker's UW institute expands its AI design toolkit." *GeekWire*, 7 December 2026. https://www.geekwire.com/2026/from-proteins-to-rna-nobel-laureate-david-bakers-uw-institute-expands-its-ai-design-toolkit/
