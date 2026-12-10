---
layout: post
lng_pair: id_20261209_code-any-shape
title: "One Image In, an Editable 3D Program Out"
author: OpenSI-Labs
category: AI Models
tags: [Code-Any-Shape, GeoFunc, 3D generation, vision-language model, arXiv]
date: 2026-12-09 05:00:00 -0800
img: /assets/img/posts/2026-12-09-code-any-shape.png
---

## A sculpture you cannot edit

Most 3D models are meshes: thousands of tiny triangles stitched into a surface. They look right, but they remember nothing about what they are. A chair mesh does not know which triangles form a leg, so making the legs longer means pushing vertices around by hand.

Code remembers. A program that builds a chair from a seat, four legs and a backrest, each with numbers for size and angle, can be edited by changing a number. On 7 December, a Johns Hopkins team led by Zehan Zheng and Alan Yuille posted Code-Any-Shape, a 4-billion-parameter vision-language model that reads one image and writes such a program in a single pass. The program runs in Blender, the free 3D software, and produces the object.

## Why this was hard

Earlier image-to-program systems were confined to mechanical CAD parts, or worked like a patient apprentice: write some code, render it, compare with the picture, fix, repeat. That loop works, but each round costs time and money.

Code-Any-Shape skips the loop. The trick was teaching it a language worth speaking. The team built GeoFunc, a single geometry language for parts, furniture, equipment and organic shapes alike, then assembled CAS-600K: 617,000 triplets of image, 3D shape and the program that builds it, across 19,800 categories and five domains. About 521,000 were translated from existing datasets; 96,000 were written by an agent pipeline. Every program was executed and kept only if it reproduced its shape. The model was then trained first by imitation, then by reinforcement learning with rewards graded on the executed geometry — not on whether the code merely looked plausible.

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Not a mesh — a recipe</text>
<rect x="15" y="80" width="140" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<rect x="55" y="105" width="60" height="45" fill="none" stroke="#2e6fb0" stroke-width="3"/>
<circle cx="72" cy="120" r="7" fill="#f2b134"/><path d="M55 150 L85 125 L100 140 L115 128 L115 150 Z" fill="#2e6fb0"/>
<text x="85" y="175" text-anchor="middle" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">One image</text>
<text x="168" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="195" y="80" width="140" height="110" rx="10" fill="#2e6fb0"/>
<text x="265" y="125" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Code-Any-</text>
<text x="265" y="150" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">Shape 4B</text>
<text x="265" y="175" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">One pass</text>
<text x="348" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="375" y="80" width="140" height="110" rx="10" fill="#17365d"/>
<text x="445" y="115" text-anchor="middle" font-size="15" fill="#9fd08a" font-family="monospace">seat(w, d)</text>
<text x="445" y="140" text-anchor="middle" font-size="15" fill="#f2b134" font-family="monospace">leg(h=0.45)</text>
<text x="445" y="165" text-anchor="middle" font-size="15" fill="#ffffff" font-family="monospace">back(angle)</text>
<text x="528" y="142" font-size="24" fill="#1a1a2e">→</text>
<rect x="555" y="80" width="115" height="110" rx="10" fill="#eef3f8" stroke="#2e6fb0" stroke-width="2"/>
<path d="M585 150 L625 130 L650 145 L610 165 Z M585 150 L585 175 M610 165 L610 185 M650 145 L650 170 M625 130 L625 105 L650 115 L650 145" fill="none" stroke="#c0392b" stroke-width="3"/>
<text x="612" y="200" text-anchor="middle" font-size="14" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Editable 3D</text>
<text x="340" y="240" text-anchor="middle" font-size="15" fill="#444444" font-family="sans-serif">Change a number, and the shape changes with it.</text>
</svg>
<figcaption>One image becomes a program; the program, not a frozen mesh, is the product.</figcaption>
</figure>

## The numbers, and their asterisk

On the authors' CAS-Bench — 2,000 objects drawn from all 27 source collections — Code-Any-Shape solved 80.7% in one pass, where "solved" means the generated surface sits within a tight distance of the reference. The strongest frontier model, writing Blender Python in one pass without tools, solved 47.5%. Against slow render-and-compare agents, the authors report matching quality at roughly 200 times lower cost, plus leading results on three external benchmarks.

Read the asterisk before celebrating. This is a preprint, not yet peer-reviewed, and CAS-Bench is the authors' own test. The input images in the dataset are clean, untextured renders from a fixed angle, not cluttered phone photos. And the model recovers geometry only: no surface texture, no material, no idea whether the chair would hold your weight.

<figure>
<svg viewBox="0 0 680 280" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="34" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Shapes solved on CAS-Bench (2,000 objects)</text>
<text x="20" y="105" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Code-Any-Shape-4B</text>
<rect x="20" y="118" width="484" height="38" rx="6" fill="#2e6fb0"/>
<text x="515" y="144" font-size="18" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">80.7%</text>
<text x="20" y="190" font-size="15" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Strongest frontier model, one pass</text>
<rect x="20" y="203" width="285" height="38" rx="6" fill="#b0bec5"/>
<text x="316" y="229" font-size="18" font-weight="bold" fill="#546e7a" font-family="sans-serif">47.5%</text>
<text x="340" y="268" text-anchor="middle" font-size="14" fill="#444444" font-family="sans-serif">Solved = surface distance to the reference below 0.02 (authors' benchmark).</text>
</svg>
<figcaption>80.7% against 47.5% for the strongest frontier model writing Blender Python in one pass.</figcaption>
</figure>

## Why it matters anyway

The deeper shift is what a 3D object becomes. A mesh is a photograph of a shape; a program is its recipe. Recipes can be diffed, versioned, searched and remixed like text. "Make it taller, keep the proportions" stops being a modelling chore and becomes an edit to one parameter. If image-to-program generation keeps improving, the bottleneck in 3D design moves from sculpting surfaces to stating intent — the same move word processors made when documents stopped being pictures of pages.

## Discussion

When a single image can become an editable program, who owns the design: the person who took the picture, the maker of the original object, or the model that wrote the code?

## References

Zheng, Z., Cao, W., Wang, C., Wang, X., Xu Fei, E., Xie, J., Liu, Y., Chen, J. and Yuille, A. "Code Any Shape: Feedforward 3D Program Generation from a Single Image." *arXiv preprint* arXiv:2612.11712, 7 December 2026. https://arxiv.org/abs/2612.11712

Zheng, Z. et al. "CAS-600K dataset and CAS-Bench." *Hugging Face*, December 2026. https://huggingface.co/datasets/Dyfcalid/CAS-600K

"Code Any Shape: Feedforward 3D Program Generation from a Single Image." *Hugging Face Papers*, 7 December 2026. https://huggingface.co/papers/2612.11712
