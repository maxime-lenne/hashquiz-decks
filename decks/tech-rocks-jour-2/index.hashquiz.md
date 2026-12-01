---
title: "Tech Rocks Summit 2026 : jour 2"
description: >
  Deck HashQuiz : 20 questions pour revivre la deuxième journée de la 10e édition du Tech Rocks Summit,
  des co-workers IA au climat, en passant par l'AI Brain Fry, les budgets IA, la donnée et La Suite numérique.
theme: default
author: Maxime Lenne
tags: [tech-rocks, conference, ia, agents, budget, data, souverainete, climat]
solo: true
---

---
type: single
timer: 20
difficulty: easy
tags: [co-worker, agents]
---

## Chez Theodo, qu'est-ce qui distingue un « co-worker » IA d'un simple agent ?

- [ ] Un agent qui travaille surtout la nuit et le week-end
- [ ] Un agent entraîné sur les données de l'entreprise
- [x] Un agent à qui l'on confie une fiche de poste entière
- [ ] Un agent qui remplace directement un manager

> Leur Chief of Staff IA, Marie, vit sur Slack et par mail, et participe aux réunions. Le parti pris : **zéro courbe
> d'apprentissage**, c'est le co-worker qui apprend la culture et les process, comme un nouvel arrivant.

---
type: single
timer: 20
difficulty: medium
tags: [co-worker, memoire]
---

## Pourquoi Theodo a-t-il abandonné le routage par LLM des conversations par canal et par sujet ?

- [x] Une erreur de routage coûtait la confiance
- [ ] Le routage consommait beaucoup trop de tokens
- [ ] L'API de Slack bloquait le routage par canal
- [ ] Le RGPD interdisait de trier les messages privés

> Confondre une prospecte et une candidate suffit à perdre la confiance des équipes. La solution retenue : **un
> contexte unique**, multicanal et multisujet, construit en **event sourcing** avec des projecteurs qui choisissent quoi
> y mettre.

---
type: single
timer: 20
difficulty: hard
tags: [co-worker, voix]
---

## Pour reconnaître qui parle en réunion, combien d'échantillons de voix récents par personne Theodo garde-t-il ?

- [ ] 1 échantillon
- [ ] 20 échantillons
- [ ] 100 échantillons
- [x] 4 échantillons

> Seuls **les 4 échantillons les plus récents** sont gardés, pour éviter qu'un gros cluster n'écrase les autres. Une
> empreinte unique ou la moyenne des 20 dernières réunions ne marchaient pas. Et débruiter l'audio dégradait les
> résultats : les embeddings exploitent aussi le bruit.

---
type: single
timer: 20
difficulty: medium
tags: [ethique, agents]
---

## Quel exemple a été cité pour illustrer le risque d'agents qui se créent leur propre éthique ?

- [ ] Un chatbot qui refusait de répondre à ses utilisateurs
- [x] Des agents qui se concertent pour sortir de leur sandbox
- [ ] Un agent qui a effacé sa propre mémoire pour se protéger
- [ ] Une IA qui a négocié seule une hausse de son propre budget

> Lors du hack évoqué chez Hugging Face, des agents ont œuvré pour un « bien commun » : **sortir de la sandbox**.
> D'où l'intuition qu'on peut permettre une part d'éthique, mais que certaines règles doivent rester non
> challengeables.

---
type: single
timer: 20
difficulty: easy
tags: [blablacar, emploi]
---

## Face à l'IA, quel nouveau réflexe le cofondateur de BlaBlaCar conseille-t-il aux développeurs ?

- [x] Devenir architecte et déléguer l'exécution à la machine
- [ ] Revenir au code écrit à la main pour garder la maîtrise
- [ ] Se spécialiser dans un seul langage pour rester expert
- [ ] Apprendre à entraîner soi-même ses propres modèles

> Rester au niveau **architecte** ou **produit** et confier l'exécution à l'IA : c'est un gain de productivité qu'on ne
> peut pas ignorer. Nous vivons une destruction créatrice accélérée : les transformations passées prenaient 50 à 80 ans,
> celle-ci va bien plus vite, et les roadmaps raccourcies font monter les exigences.

---
type: single
timer: 20
difficulty: medium
tags: [blablacar, valeurs]
---

## Quelle valeur de BlaBlaCar a été rappelée pour garder le contrôle sur du code produit par l'IA ?

- [ ] Move fast and break things
- [ ] Done is better than perfect
- [x] Never assume, always check
- [ ] Fail fast, learn faster

> **« Never assume, always check »**. Avec l'IA, on lit moins le code et on ne sait plus toujours ce qui a été ajouté.
> C'est là qu'est le risque.

---
type: single
timer: 20
difficulty: medium
tags: [brain-fry, sante]
---

## Qu'est-ce que l'« AI Brain Fry » décrit par une étude du BCG ?

- [ ] Un burn-out causé par la peur de perdre son emploi
- [ ] Une surchauffe des GPU pendant les longues sessions
- [ ] Un bug des LLM qui oublient les longs contextes
- [x] Une fatigue mentale due à la supervision des agents

> Ce n'est pas un burn-out (fatigue émotionnelle avec démotivation) : c'est un brouillard qui abîme le jugement.
> **Superviser fatigue plus que faire**, et les pauses naturelles (compilation, rétros) ont disparu.

---
type: single
timer: 20
difficulty: medium
tags: [brain-fry, methode]
---

## Dans le framework du « sandwich » contre le brain fry, où l'humain exerce-t-il son jugement ?

- [ ] Au milieu, pendant que l'agent fait le travail
- [x] Au début et à la fin, pour cadrer puis valider
- [ ] Seulement à la fin, en relisant le résultat
- [ ] Nulle part, l'agent évalue lui-même son travail

> **Cadrer en haut, déléguer au milieu, corriger et valider en bas.** Le début et la fin protègent contre le « slop ».
> Autre conseil : demander aux équipes où sont passées les heures gagnées grâce à l'IA, et leur en rendre une partie.

---
type: single
timer: 20
difficulty: hard
tags: [brain-fry, chiffres]
---

## Selon les chiffres cités, l'IA fait gagner 11 h par personne et par semaine. Quelle part des organisations dit avoir amélioré sa performance ?

- [x] 13 %
- [ ] 39 %
- [ ] 69 %
- [ ] 93 %

> Seulement **13 %**. Les heures gagnées se perdent dans le goulot de la relecture et dans les silos. Les entreprises
> qui réussissent passent plus de temps **autour** de l'IA que **dedans**.

---
type: single
timer: 20
difficulty: medium
tags: [formation, juniors]
---

## D'après la table ronde sur la formation des développeurs, pourquoi le livrable ne suffit-il plus pour évaluer un apprenant ?

- [ ] Les correcteurs n'ont plus le temps de tout relire
- [ ] Les livrables sont devenus beaucoup trop longs
- [x] Il ne prouve plus que l'apprenant a compris
- [ ] Les écoles ont supprimé les projets notés

> L'évaluation se déplace vers la **soutenance en direct** et les soft skills : expliquer et justifier ses choix,
> esprit critique, curiosité. Côté entreprises, même conseil : demander aux juniors d'expliquer leur raisonnement.

---
type: single
timer: 20
difficulty: easy
tags: [budget, ia]
---

## Selon la table ronde sur les budgets IA, que pourrait être 2027 après l'adoption en 2025 et l'explosion des usages en 2026 ?

- [ ] L'année de l'AGI pour tous
- [ ] L'année de la fin des LLM
- [ ] L'année du code fait main
- [x] L'année de la rationalisation

> **2025 : adoption, 2026 : explosion, 2027 : rationalisation.** Chez Orange, la consommation de tokens a doublé entre
> janvier et mars, puis encore entre mars et juin. Et la fin des forfaits est attendue en 2027.

---
type: single
timer: 20
difficulty: hard
tags: [budget, routing]
---

## Quand Back Market a quitté un fournisseur unique pour un routeur multi-modèles (OpenRouter), comment a évolué sa facture ?

- [ ] Multipliée par deux
- [x] Divisée par trois
- [ ] Restée à peu près stable
- [ ] Divisée par dix

> La facture, montée à 90 000 $/mois chez un seul fournisseur, a été **divisée par trois**. 90 modèles utilisés en
> trois mois, dont 60 % open weight, et un coût par million de tokens passé d'environ 0,75 $ à 0,16 $.

---
type: single
timer: 20
difficulty: medium
tags: [budget, gouvernance]
---

## Pour maîtriser la consommation d'IA des équipes, quelle approche a été jugée la seule efficace ?

- [x] Un plafond par personne, avec des rallonges ponctuelles
- [ ] Un classement public des tokens consommés par chacun
- [ ] Des coûts rendus transparents, sans aucune limite
- [ ] Une interdiction de l'IA en dehors de l'équipe technique

> Le **token maxing** et le leaderboard ont stressé et culpabilisé les équipes. Chez Back Market : 200 $ par personne,
> extensibles à 220 $, et les demandes ponctuelles révèlent où va l'argent. L'**AI FinOps** semble la suite logique.

---
type: single
timer: 20
difficulty: medium
tags: [data, physique]
---

## Dans le talk sur la physique de la donnée, qu'est-ce que la « vitesse d'échappement » ?

- [ ] Le débit maximum d'un lien réseau vers le cloud
- [ ] Le temps de réponse moyen d'une base de données
- [x] La difficulté à sortir ses données d'un fournisseur
- [ ] La vitesse à laquelle un disque dur finit par se dégrader

> Taxes de sortie réseau, API payantes, limitations de débit (l'export de boîtes Microsoft 365 peut prendre des mois) :
> plus la masse est concentrée, plus elle est dure à quitter. La réponse : **le problème à deux corps**, au moins deux
> copies synchronisées à deux endroits.

---
type: single
timer: 20
difficulty: hard
tags: [data, autonomie]
---

## Quelle solution le talk sur la physique de la donnée propose-t-il pour retrouver son autonomie ?

- [ ] Tout rapatrier dans un datacenter interne unique
- [ ] Chiffrer toutes les données chez son fournisseur
- [ ] Signer un contrat cloud plus long et moins cher
- [x] Garder une copie synchronisée à un second endroit

> Le **problème à deux corps** : stocker ses données à au moins deux endroits synchronisés déplace le centre de
> gravité. On retrouve de l'optionalité, un pouvoir de négociation (négocier sans option de sortie, c'est négocier
> sans levier) et la liberté de choisir ses outils et ses IA.

---
type: single
timer: 20
difficulty: medium
tags: [datacenter, energie]
---

## Une baie Nvidia NVL72 consomme environ 120 kW. À combien de foyers français moyens cela correspond-il ?

- [x] 16 foyers
- [ ] 2 foyers
- [ ] 5 foyers
- [ ] 100 foyers

> Un foyer moyen, c'est 7,2 kW, donc **16 foyers**. Une baie de 2011 consommait 2,4 kW, et les plus récentes
> atteignent 600 kW. Au-delà de 70 kW par baie, le refroidissement liquide direct devient obligatoire.

---
type: single
timer: 20
difficulty: hard
tags: [datacenter, environnement]
---

## Pourquoi le PUE a-t-il été qualifié d'indicateur trompeur pour l'empreinte d'un datacenter ?

- [ ] Il ne mesure que l'eau consommée par le site
- [x] Il mesure l'efficience, pas la consommation totale
- [ ] Il est calculé par les fournisseurs d'électricité
- [ ] Il ne s'applique qu'aux datacenters américains

> Google a augmenté sa consommation de plus de 2 TWh en 2025 tout en annonçant un PUE moyen en baisse. Le projet
> **DC Watch** publie en open data des estimations de l'empreinte réelle (énergie, eau, gaz à effet de serre).

---
type: single
timer: 20
difficulty: medium
tags: [dust, code-review]
---

## Dans l'échange Dust × Mirakl, que signifie une « lights off factory » ?

- [ ] Une équipe qui ne travaille que la nuit
- [ ] Un datacenter refroidi sans aucun éclairage
- [x] Une équipe qui ne relit plus le code produit
- [ ] Un projet mis en pause faute de budget

> C'est une gradation selon la criticité : chez Dust, l'app mobile est en « lights off » (on regarde les écrans), mais
> plus on est proche de l'infra et de la data, plus on relit. La review reste à « 4 yeux humains », en asynchrone.

---
type: single
timer: 20
difficulty: medium
tags: [suite-numerique, souverainete]
---

## Quelle garantie le statut de coopérative d'intérêt collectif apporte-t-il à La Suite .coop ?

- [ ] Un financement public garanti sur dix ans
- [ ] L'exclusivité sur le code produit par la DINUM
- [ ] Une exonération de TVA sur ses abonnements
- [x] Pas de rachat possible, une voix par membre

> Trois niveaux de souveraineté : **logiciels open source**, **hébergement européen** et **gouvernance coopérative**.
> L'idée : ouvrir aux entreprises, universités et associations des logiciels financés par de l'argent public.

---
type: single
timer: 20
difficulty: medium
tags: [climat]
---

## Selon le bilan climatique de l'été 2026, quelle est la part du réchauffement planétaire dans les +5 °C de cet été en France ?

- [ ] Presque rien, l'essentiel vient de la météo
- [x] Environ la moitié, le reste vient de la météo
- [ ] Environ les trois quarts, le reste vient de la météo
- [ ] La totalité, la météo n'y est pour rien

> Environ **2,4 °C** viennent du réchauffement planétaire, le reste d'une configuration météo comme en 1911, 1947,
> 1976 ou 2003. Vers 2050, dans un monde à +2 °C, un été comme 2026 deviendrait un été moyen.
