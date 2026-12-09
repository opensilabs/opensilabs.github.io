---
layout: post
lng_pair: id_20261208_rfdpoly
title: "AI Now Designs RNA That Never Existed"
author: OpenSI-Labs
category: AI for Science
tags: [RFDpoly, NA-MPNN, RNA design, David Baker, Nature Methods]
date: 2026-12-08 05:00:00 -0800
img: /assets/img/posts/2026-12-08-rfdpoly-rna-design.png
---

## From proteins to RNA

David Baker won the 2024 Nobel Prize in Chemistry for designing proteins that never existed in nature. On 7 December, his institute at the University of Washington reported the same trick for RNA — the molecule that carries genetic instructions, regulates cells and speeds up chemical reactions. Two papers in *Nature Methods* describe AI tools that invent new RNA shapes, and laboratory tests showing the molecules really fold that way.

"We can create RNA structures and protein–RNA assemblies that have never existed before," Baker said. That is not a metaphor. One designed RNA fold was checked against every known RNA structure in the databases and had no close match.

## Shape first, letters second

Designing RNA is a two-part puzzle. First you need a three-dimensional shape. Then you need a sequence of chemical letters — A, U, G and C — that will fold into that shape on its own. Get either part wrong and the molecule collapses into something else.

The team split the puzzle between two models. RFDpoly, a diffusion model, invents the shape: it starts from noise and gradually sharpens it into an RNA, DNA or protein backbone, following instructions such as which parts should pair up. NA-MPNN then reads that backbone and chooses the letters, treating protein residues and DNA or RNA bases as nodes in one shared geometric graph.

<figure>
<svg viewBox="0 0 680 300" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Shape first, letters second</text>
<rect x="15" y="65" width="200" height="125" rx="10" fill="#2e6fb0"/>
<text x="115" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">RFDpoly</text>
<text x="115" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Invents the 3D shape</text>
<text x="115" y="163" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">RNA · DNA · protein</text>
<rect x="240" y="65" width="200" height="125" rx="10" fill="#c0392b"/>
<text x="340" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">NA-MPNN</text>
<text x="340" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Chooses the letters</text>
<text x="340" y="163" text-anchor="middle" font-size="14" fill="#f5d6d0" font-family="sans-serif">A · U · G · C</text>
<rect x="465" y="65" width="200" height="125" rx="10" fill="#1a1a2e"/>
<text x="565" y="105" text-anchor="middle" font-size="18" font-weight="bold" fill="#ffffff" font-family="sans-serif">Lab test</text>
<text x="565" y="138" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">SHAPE-seq · cryo-EM</text>
<text x="565" y="163" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">42 / 50</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="90" y="220" width="500" height="48" rx="10" fill="#f4f1ea" stroke="#dddddd"/>
<text x="340" y="250" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">First the shape, then the sequence that folds into it.</text>
</svg>
<figcaption>First the shape, then the sequence that folds into it.</figcaption>
</figure>

Why was this hard until now? RNA is floppy, and examples are scarce: as of January 2025 the Protein Data Bank held about 9,000 RNA-containing structures against 235,000 protein ones. Earlier RNA design mostly meant flat, two-dimensional patterns or rigid origami built from known fragments. RFDpoly instead learns the bent helices, bulges and odd contacts of natural RNA folds — and can go beyond them.

## The lab check

A design on a screen proves little, so the team made the molecules. Of 50 compact RNA designs tested by chemical probing (SHAPE-seq, which reveals which parts are paired), 42 matched their target patterns. For one design, cryo-electron microscopy produced a 6.6-angstrom reconstruction whose overall fold matched the design, interwoven helices and all. A designed protein–DNA complex went further: its crystal structure sat just 1.76 angstroms from the computer model — nearly exact at molecular scale.

<figure>
<svg viewBox="0 0 680 260" xmlns="http://www.w3.org/2000/svg" role="img" style="max-width:100%;height:auto;background:#ffffff;">
<text x="340" y="32" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">RNA designs that folded as intended</text>
<text x="30" y="95" font-size="15" fill="#333333" font-family="sans-serif">50 compact designs tested</text>
<rect x="30" y="112" width="504" height="36" rx="6" fill="#2e6fb0"/>
<rect x="534" y="112" width="96" height="36" rx="6" fill="#d9dee6"/>
<text x="282" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">42</text>
<text x="582" y="136" text-anchor="middle" font-size="17" font-weight="bold" fill="#555555" font-family="sans-serif">8</text>
<text x="340" y="190" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">42 of 50 matched their target pattern in SHAPE-seq.</text>
</svg>
<figcaption>42 of 50 matched their target pattern in SHAPE-seq.</figcaption>
</figure>

## Why it matters

The obvious uses are RNA medicines, molecular sensors and tools for controlling genes. The deeper point is different. Protein design worked because shape determines function, and AI learned to propose shapes nature never tried. RNA has now crossed the same line: it stops being only a message to be read and becomes a material to be engineered, with the same design loop — propose, build, measure — that produced new enzymes and vaccines.

The limits are real. These are designed structures, not yet designed functions: folding correctly is the entry ticket, not the job itself. RNA structure prediction is still far less accurate than protein prediction, which makes screening designs harder. But 42 out of 50 is not a lucky hit. It is a working pipeline.

## Discussion

If AI can now invent RNA shapes nature never made, which should come first: RNA drugs designed from scratch, or RNA machines that sense and respond inside cells?

## References

Favor, A., Quijano, R., Chernova, E., et al. "De novo design of RNA and nucleoprotein complexes." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03340-2

Kubaney, A., Favor, A., et al. "Nucleic acid sequence design and protein–DNA specificity prediction with NA-MPNN." *Nature Methods*, 7 December 2026. https://doi.org/10.1038/s41592-026-03313-5

Stiffler, L. "From proteins to RNA: Nobel laureate David Baker's UW institute expands its AI design toolkit." *GeekWire*, 7 December 2026. https://www.geekwire.com/2026/from-proteins-to-rna-nobel-laureate-david-bakers-uw-institute-expands-its-ai-design-toolkit/
