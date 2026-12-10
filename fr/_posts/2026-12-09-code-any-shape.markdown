---
layout: post
lng_pair: id_20261209_code-any-shape
title: "Une image entre, un programme 3D modifiable sort"
author: OpenSI-Labs
category: Modèles d'IA
tags: [Code-Any-Shape, GeoFunc, 3D generation, vision-language model, arXiv]
date: 2026-12-09 05:00:00 -0800
img: /assets/img/posts/2026-12-09-code-any-shape.png
---

## Une sculpture qu'on ne peut pas retoucher

La plupart des modèles 3D sont des maillages : des milliers de petits triangles cousus en surface. Ils ont l'air justes, mais ne se souviennent de rien. Le maillage d'une chaise ignore quels triangles forment un pied ; allonger les pieds, c'est pousser des sommets à la main.

Le code, lui, se souvient. Un programme qui construit une chaise à partir d'une assise, de quatre pieds et d'un dossier, chacun avec ses dimensions et ses angles, se modifie en changeant un nombre. Le 7 décembre, une équipe de Johns Hopkins menée par Zehan Zheng et Alan Yuille a publié Code-Any-Shape, un modèle vision-langage de 4 milliards de paramètres qui lit une image et écrit un tel programme en un seul passage. Le programme s'exécute dans Blender, le logiciel 3D libre, et produit l'objet.

## Pourquoi c'était difficile

Les systèmes image-vers-programme antérieurs se limitaient aux pièces mécaniques de CAO, ou travaillaient comme un apprenti patient : écrire du code, le rendre, comparer à l'image, corriger, recommencer. La boucle fonctionne, mais chaque tour coûte du temps et de l'argent.

Code-Any-Shape saute la boucle. L'astuce : lui apprendre d'abord une langue qui vaille la peine. L'équipe a créé GeoFunc, un langage géométrique unique pour les pièces, le mobilier, les équipements et les formes organiques, puis assemblé CAS-600K : 617 000 triplets image, forme 3D et programme qui la construit, sur 19 800 catégories et cinq domaines. Environ 521 000 viennent de jeux de données existants traduits, 96 000 d'une chaîne d'agents. Chaque programme a été exécuté et conservé seulement s'il reproduisait sa forme. Le modèle a ensuite appris par imitation, puis par apprentissage par renforcement récompensé sur la géométrie exécutée — pas sur l'allure du code.

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Pas un maillage — une recette</text>
<rect x="15" y="80" width="140" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<rect x="55" y="105" width="60" height="45" fill="none" stroke="#2e6fb0" stroke-width="3"/>
<circle cx="72" cy="120" r="7" fill="#f2b134"/><path d="M55 150 L85 125 L100 140 L115 128 L115 150 Z" fill="#2e6fb0"/>
<text x="85" y="175" text-anchor="middle" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Une image</text>
<text x="168" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="195" y="80" width="140" height="110" rx="10" fill="#2e6fb0"/>
<text x="265" y="125" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Code-Any-</text>
<text x="265" y="150" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Shape 4B</text>
<text x="265" y="175" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">Un seul passage</text>
<text x="348" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="375" y="80" width="140" height="110" rx="10" fill="#17365d"/>
<text x="445" y="115" text-anchor="middle" font-size="15" fill="#9fd08a" font-family="monospace">seat(w, d)</text>
<text x="445" y="140" text-anchor="middle" font-size="15" fill="#f2b134" font-family="monospace">leg(h=0.45)</text>
<text x="445" y="165" text-anchor="middle" font-size="15" fill="#ffffff" font-family="monospace">back(angle)</text>
<text x="528" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="555" y="80" width="115" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<path d="M585 150 L625 130 L650 145 L610 165 Z M585 150 L585 175 M610 165 L610 185 M650 145 L650 170 M625 130 L625 105 L650 115 L650 145" fill="none" stroke="#c0392b" stroke-width="3"/>
<text x="612" y="200" text-anchor="middle" font-size="14" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">3D modifiable</text>
<text x="340" y="240" text-anchor="middle" font-size="15" fill="#444444" font-family="sans-serif">Changez un nombre, la forme suit.</text>
</svg>
<figcaption>Une image devient un programme ; le produit, c'est le programme, pas un maillage figé.</figcaption>
</figure>

## Les chiffres, et leur astérisque

Sur CAS-Bench, le banc des auteurs — 2 000 objets tirés des 27 collections sources — Code-Any-Shape en résout 80,7 % en un passage, « résolu » signifiant une surface générée très proche de la référence. Le meilleur modèle frontière, écrivant du Python Blender en un passage sans outils, en résout 47,5 %. Face aux agents lents de type rendre-et-comparer, les auteurs annoncent une qualité comparable pour un coût environ 200 fois moindre, et la tête sur trois bancs externes.

Lisez l'astérisque avant de célébrer. C'est une prépublication, pas encore évaluée par les pairs, et CAS-Bench est l'examen des auteurs. Les images d'entrée du jeu de données sont des rendus propres, sans texture, sous un angle fixe — pas des photos de téléphone encombrées. Et le modèle ne récupère que la géométrie : ni texture, ni matériau, ni idée de savoir si la chaise vous porterait.

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Formes résolues sur CAS-Bench (2 000 objets)</text>
<text x="20" y="105" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Code-Any-Shape-4B</text>
<rect x="20" y="118" width="484" height="38" rx="6" fill="#2e6fb0"/>
<text x="515" y="144" font-size="18" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">80.7%</text>
<text x="20" y="190" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Meilleur modèle frontière, un passage</text>
<rect x="20" y="203" width="285" height="38" rx="6" fill="#b0bec5"/>
<text x="316" y="229" font-size="18" font-weight="bold" fill="#546e7a" font-family="sans-serif">47.5%</text>
<text x="340" y="268" text-anchor="middle" font-size="14" fill="#444444" font-family="sans-serif">Résolu = distance à la surface de référence sous 0,02 (banc des auteurs).</text>
</svg>
<figcaption>80,7 % contre 47,5 % pour le meilleur modèle frontière écrivant du Python Blender en un passage.</figcaption>
</figure>

## Pourquoi cela compte quand même

Le changement profond, c'est ce que devient un objet 3D. Un maillage est la photographie d'une forme ; un programme en est la recette. Les recettes se comparent, se versionnent, se cherchent et se remixent comme du texte. « Plus haut, mêmes proportions » cesse d'être une corvée de modélisation pour devenir l'édition d'un paramètre. Si la génération de programmes depuis une image continue de progresser, le goulot de la conception 3D passera de la sculpture des surfaces à l'expression de l'intention — le même pas que le traitement de texte quand les documents ont cessé d'être des photos de pages.

## Discussion

Quand une seule image peut devenir un programme modifiable, à qui appartient le design : à la personne qui a pris la photo, au fabricant de l'objet original, ou au modèle qui a écrit le code ?

## Références

Zheng, Z., Cao, W., Wang, C., Wang, X., Xu Fei, E., Xie, J., Liu, Y., Chen, J. and Yuille, A. "Code Any Shape: Feedforward 3D Program Generation from a Single Image." *arXiv preprint* arXiv:2612.11712, 7 December 2026. https://arxiv.org/abs/2612.11712

Zheng, Z. et al. "CAS-600K dataset and CAS-Bench." *Hugging Face*, December 2026. https://huggingface.co/datasets/Dyfcalid/CAS-600K

"Code Any Shape: Feedforward 3D Program Generation from a Single Image." *Hugging Face Papers*, 7 December 2026. https://huggingface.co/papers/2612.11712
