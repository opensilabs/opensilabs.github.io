---
layout: post
lng_pair: id_20261203_molmoweb2
title: "Une IA gratuite navigue-t-elle mieux que Claude sur le web ?"
author: OpenSI-Labs
category: Agents IA
tags: [MolmoWeb 2, agents web, Ai2, apprentissage par renforcement, Qwen3.5]
date: 2026-12-03 05:00:00 -0800
img: /assets/img/posts/2026-12-03-molmoweb-2-open-web-agent.png
---

## Le test de la course

« Trouve deux restaurants à Capitol Hill, une table pour quatre samedi à 19 h — et compare cuisines, prix et avis. »

Exemple d'Ai2 pour son agent. Une course faite sans y penser : chercher, ouvrir des onglets, comparer, sans oublier la demande. Des dizaines de clics, et chaque étape peut vous perdre.

Le 2 décembre, Ai2 a publié MolmoWeb 2, une famille d'agents web visuels qui fait ce genre de travail — et qui, sur deux tests, le fait mieux que Claude Opus 4.6, fleuron d'Anthropic. Trois tailles, 4, 9 et 27 milliards de paramètres, sur Qwen3.5, le modèle ouvert d'Alibaba, et tout est public : poids, données, code, évaluation et rapport, sous licence Apache 2.0. Le plus petit tourne sur un seul GPU grand public.

## Voir le web comme vous

MolmoWeb 2 ne travaille qu'à partir des pixels. Il regarde une capture d'écran — 1280×720 — et décide de l'action suivante : cliquer, taper, faire défiler. Il ne lit jamais le code sous-jacent, l'arbre DOM qui indique où se trouve chaque bouton. Il fonctionne donc sur n'importe quel site, même imprévu. Le prix : trouver un bouton dans une image est plus difficile que le chercher dans une liste.

## D'abord observer, puis s'entraîner

Le plus intéressant, c'est la façon dont il a appris : trois étapes, dont la dernière est le cœur du sujet.

D'abord, deux rounds de supervisé — apprendre par imitation. Ai2 a construit MolmoWebMix 2, environ 34 000 sessions enregistrées : plus de sites, des tâches plus difficiles (les ratées reprises avec GLM-5.3-Flash comme enseignant), des tâches multi-sites, et des demandes à refuser.

Puis le renforcement — apprendre en faisant. Au lieu de copier des démonstrations, l'agent a essayé lui-même des tâches sur des sites réels, noté par un juge. S'entraîner sur le web réel est délicat : pages lentes, tâches de longueur variable. Ai2 a exécuté les sessions de façon asynchrone — le modèle apprend des tentatives terminées pendant que d'autres fenêtres travaillent encore — chaque étape environ trois fois plus rapide. Son juge note toute une session en un seul appel, au lieu d'un appel par capture d'écran.

La différence entre un élève qui n'a fait que regarder un professeur et un élève qui a pratiqué : l'imitation enseigne les gestes ; la pratique, quand les utiliser.

<figure>
<svg viewBox="0 0 680 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig1-title fig1-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig1-title">Trois étapes : observer, puis s'entraîner</title>
<desc id="fig1-desc">Deux étapes supervisées sur environ 34 000 sessions de navigation, puis un apprentissage par renforcement sur des sites réels, avec un juge qui note chaque tentative.</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Trois étapes : observer, puis s'entraîner</text>
<rect x="15" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="115" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">1 · Supervisé</text>
<text x="115" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Apprendre les gestes</text>
<text x="115" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">≈ 34 000 sessions</text>
<text x="115" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">de navigation enregistrées</text>
<rect x="240" y="60" width="200" height="130" rx="10" fill="#2e6fb0"/>
<text x="340" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">2 · Supervisé</text>
<text x="340" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">Tâches difficiles + refuser</text>
<text x="340" y="150" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">tâches multi-sites, refus</text>
<text x="340" y="172" text-anchor="middle" font-size="14" fill="#cfe2f3" font-family="sans-serif">GLM-5.3-Flash enseignant</text>
<rect x="465" y="60" width="200" height="130" rx="10" fill="#1a1a2e"/>
<text x="565" y="95" text-anchor="middle" font-size="17" font-weight="bold" fill="#ffffff" font-family="sans-serif">3 · Renforcement</text>
<text x="565" y="125" text-anchor="middle" font-size="15" fill="#ffffff" font-family="sans-serif">S'entraîner en direct</text>
<text x="565" y="150" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">le juge note chaque essai</text>
<text x="565" y="172" text-anchor="middle" font-size="14" fill="#c9cdd4" font-family="sans-serif">asynchrone : ≈ 3× plus vite</text>
<text x="228" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<text x="453" y="135" text-anchor="middle" font-size="20" font-weight="bold" fill="#777777" font-family="sans-serif">→</text>
<rect x="40" y="220" width="600" height="56" rx="10" fill="#f4f1ea" stroke="#dddddd" stroke-width="1.5"/>
<text x="340" y="255" text-anchor="middle" font-size="15" fill="#333333" font-family="sans-serif">L'imitation enseigne les gestes. La pratique enseigne quand les utiliser.</text>
<text x="340" y="300" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">Une boucle par étape : capture → action → juge.</text>
</svg>
<figcaption>D'abord observer, puis s'entraîner : deux étapes supervisées, puis l'apprentissage par renforcement sur des sites réels.</figcaption>
</figure>

## Les chiffres — et l'astérisque

Pour le modèle de 27 milliards, la pratique a payé. Sur Online-Mind2Web, la réussite est passée de 64,8 % après le seul supervisé à 75,3 % après le renforcement. Sur Odysseys, des parcours plus longs, les tâches parfaites sont passées de 37,8 % à 46,0 % — devant les 44,5 % de Claude Opus 4.6. Sur WebVoyager, 94,2 %, juste derrière GLM-5.3-Flash à 95,4 %. Même le modèle de 4 milliards — 16 à 24 gigaoctets — atteint 60,3 %.

La comparaison mérite son astérisque, et Ai2 l'imprime. Tous ces scores sont ses propres mesures, sur le web réel, où les pages changent et les méthodes diffèrent. Le juge du 75,3 % est GPT-6 Luna, modèle fermé d'OpenAI — le même qui fournissait la récompense. La répétition par Ai2 du Fara1.5-27B de Microsoft donne 57,0 %, contre 72,3 % annoncés par Microsoft. Lisez le classement comme « devant Claude sur ces deux mesures, selon ce juge », et non comme un verdict. Ce que les chiffres prouvent, c'est l'entraînement : le même modèle a gagné dix points.

<figure>
<svg viewBox="0 0 680 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-labelledby="fig2-title fig2-desc" style="max-width:100%;height:auto;background:#ffffff;">
<title id="fig2-title">Online-Mind2Web : taux de réussite</title>
<desc id="fig2-desc">MolmoWeb 2 27B à 75,3 %, devant GLM-5.3-Flash à 70,7 % et Claude Opus 4.6 à 65,8 % ; le modèle 4B atteint 60,3 % et la base Qwen3.5 41,4 %.</desc>
<text x="340" y="30" text-anchor="middle" font-size="20" font-weight="bold" fill="#1a1a2e" font-family="sans-serif">Online-Mind2Web : taux de réussite</text>
<text x="30" y="80" font-size="15" fill="#333333" font-family="sans-serif">MolmoWeb 2 · 27B</text>
<rect x="210" y="62" width="399" height="30" rx="5" fill="#2e6fb0"/>
<text x="620" y="83" font-size="15" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">75,3 %</text>
<text x="30" y="130" font-size="15" fill="#333333" font-family="sans-serif">GLM-5.3-Flash</text>
<rect x="210" y="112" width="375" height="30" rx="5" fill="#8a97a8"/>
<text x="596" y="133" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">70,7 %</text>
<text x="30" y="180" font-size="15" fill="#333333" font-family="sans-serif">Claude Opus 4.6</text>
<rect x="210" y="162" width="349" height="30" rx="5" fill="#8a97a8"/>
<text x="570" y="183" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">65,8 %</text>
<text x="30" y="230" font-size="15" fill="#333333" font-family="sans-serif">MolmoWeb 2 · 4B</text>
<rect x="210" y="212" width="320" height="30" rx="5" fill="#2e6fb0"/>
<text x="541" y="233" font-size="15" font-weight="bold" fill="#2e6fb0" font-family="sans-serif">60,3 %</text>
<text x="30" y="280" font-size="15" fill="#333333" font-family="sans-serif">Qwen3.5-27B de base</text>
<rect x="210" y="262" width="219" height="30" rx="5" fill="#c9cdd4"/>
<text x="440" y="283" font-size="15" font-weight="bold" fill="#555555" font-family="sans-serif">41,4 %</text>
<text x="340" y="330" text-anchor="middle" font-size="14" fill="#777777" font-family="sans-serif">Mesures d'Ai2 ; juge GPT-6 Luna. L'entraînement seul ajoute ≈ 10 points.</text>
</svg>
<figcaption>Le modèle 27B devance Claude Opus 4.6 sur ce test — et le modèle 4B n'est pas loin derrière.</figcaption>
</figure>

## Le résultat de sécurité est la surprise

Le chiffre le plus intéressant n'est pas un score. Un agent qui agit seul doit savoir quand ne pas agir : fraude, désinformation, pire. Ai2 a ajouté 4 000 exemples de refus à l'entraînement supervisé. Le taux de refus du modèle de 27 milliards est passé de 61,9 % à 95,5 % sur WebTailBench-Refusals.

Puis la surprise : il est resté là. Le renforcement ne récompensait que la réussite des tâches inoffensives — jamais le comportement sûr — et pourtant le modèle final refuse toujours 95,5 % des demandes nuisibles. Un peu d'entraînement à la sécurité, enseigné avant la pratique, a survécu à une optimisation qui ne l'a jamais payé pour être prudent.

Cela va à l'encontre d'une idée reçue : la sécurité serait une lourde taxe, et tout entraînement qui ne récompense que les résultats finirait par l'effacer. Ici, une petite dose délibérée a tenu. Cela montre aussi pourquoi la sécurité doit être mesurée séparément de la réussite : un modèle peut s'améliorer pour terminer des tâches tout en empirant pour refuser les mauvaises — seul un test séparé le détecterait.

## Pourquoi c'est important

Le modèle est fort, mais la recette est l'histoire. Les agents web deviennent la façon d'utiliser les logiciels — non plus en apprenant des menus, mais en disant à un agent ce qu'on veut. Jusqu'à présent, les plus capables étaient surtout fermés : utilisables, mais pas étudiables, adaptables, ni exécutables chez soi. MolmoWeb 2 publie toute la méthode : n'importe quelle équipe peut entraîner un agent spécialisé pour ses sites, et le faire tourner là où ses données restent privées — Ai2 fournit une extension Chrome qui n'envoie les données que vers un serveur GPU contrôlé par l'utilisateur.

L'écart entre agents ouverts et fermés pourrait se refermer comme l'open source referme les écarts : non pas en dépensant plus que les leaders, mais en copiant une recette publiée et en l'améliorant en public. La leçon pratique : enseigner d'abord les gestes, puis laisser l'agent s'entraîner sur le web réel — et lui apprendre quand dire non avant la pratique, car une leçon apprise tôt survit.

## Discussion

Si un agent gratuit tournant sur votre ordinateur navigue aussi bien qu'un modèle phare, pour quoi payez-vous le modèle phare — pour le modèle lui-même, ou pour la promesse qu'il se comportera bien ?

## Références

Allen Institute for AI. « Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning. » Blog Hugging Face, 2 décembre 2026. https://huggingface.co/blog/allenai/molmoweb2

Allen Institute for AI. Rapport technique MolmoWeb 2, décembre 2026 (lié depuis l'annonce Hugging Face ci-dessus).

« Ai2 Releases Open MolmoWeb 2 Web Agents. » Wisevoter, 3 décembre 2026. https://wisevoter.com/world/2026/12/03/ai2-releases-open-molmoweb-2-web-agents

« Ai2 Releases MolmoWeb2 Web Agent, but Closed OpenAI Judge Grades Its 75.3% Score. » TechTimes, 3 décembre 2026. https://www.techtimes.com/articles/332113/20261203/ai2-releases-open-molmoweb2-web-agent-closed-openai-judge-grades-its-753-score.htm
