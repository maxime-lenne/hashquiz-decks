---
title: "Tech Rocks Summit 2026 : jour 1"
description: >
  Deck HashQuiz : 20 questions pour revivre la première journée de la 10e édition du Tech Rocks Summit,
  de la keynote polaire à la souveraineté numérique, en passant par les agents IA, le legacy et les médias.
theme: default
author: Maxime Lenne
tags: [tech-rocks, conference, ia, agents, securite, architecture, souverainete]
solo: true
---

---
type: single
timer: 20
difficulty: easy
tags: [keynote, incertitude]
---

## Pour l'explorateur polaire de la keynote, quels sont les trois piliers pour avancer face à l'incertitude ?

- [ ] Vitesse, courage et chance
- [x] Sécurité, complémentarité et confiance
- [ ] Préparation, budget et matériel
- [ ] Leadership, discipline et solitude

> La keynote d'ouverture repose sur **sécurité** (physique et psychologique), **complémentarité** (des profils
> différents, y compris un « grincheux ») et **confiance** (en soi et mutuelle). Ce n'est pas la certitude qui fait
> avancer, mais la capacité d'un collectif à avancer ensemble face à l'inconnu.

---
type: single
timer: 20
difficulty: medium
tags: [keynote, incertitude]
---

## Enfant, face à la peur, quelle émotion l'explorateur a-t-il choisi de cultiver à la place ?

- [ ] L'indifférence
- [ ] La colère
- [x] L'appréhension
- [ ] L'excitation

> La peur paralyse, l'**appréhension** rend vigilant et concentré. Il a fait ce choix après une mauvaise note à
> l'école, et l'a gardé jusque sous la banquise.

---
type: single
timer: 20
difficulty: medium
tags: [keynote, risque]
---

## Coincés dans la glace en kayak au Groenland, quel piège l'explorateur et son coéquipier ont-ils identifié ?

- [ ] Un matériel trop lourd
- [x] Le danger progressif : quand tout va bien, on perd en vigilance
- [ ] Une mauvaise carte des fjords
- [ ] Un désaccord sur l'itinéraire

> Tout allait bien, alors ils se sont engagés dans les fjords sans vigilance, jusqu'à se retrouver bloqués à 100 m de
> la côte. La leçon : **se méfier quand tout va bien**, car le risque progressif endort l'attention.

---
type: single
timer: 20
difficulty: hard
tags: [keynote, equipe]
---

## Pourquoi les stages de sélection des expéditions durent-ils plus de 15 jours ?

- [ ] Pour apprendre à plonger sous la glace
- [ ] Pour perdre du poids avant le départ
- [x] Parce que l'humain met 10 à 15 jours à s'habituer à un nouvel environnement
- [ ] Parce que c'est la durée minimale d'une assurance polaire

> On ne voit vraiment quelqu'un qu'une fois l'effet de nouveauté passé, soit **10 à 15 jours**. Ces stages, par exemple
> en Finlande, testent surtout la patience et la persévérance (on laisse quelqu'un attendre sous une tente pour
> observer sa réaction).

---
type: single
timer: 20
difficulty: medium
tags: [legacy, architecture]
---

## Dans le talk sur le legacy, que désigne un « big ball of mud » ?

- [ ] Un monolithe bien découpé en couches
- [x] Un système si emmêlé qu'on ne peut extraire aucune classe de ses cycles de dépendances
- [ ] Une base de données sans index
- [ ] Un microservice devenu trop gros

> Exemple montré : 463 classes en 10 composants, avec tant de dépendances que le centre du graphe est presque noir.
> Résultat : chaque fonctionnalité coûte plus cher que la précédente et personne n'ose toucher au cœur du système.

---
type: single
timer: 30
difficulty: hard
tags: [legacy, architecture]
---

## Pour transformer un legacy, dans quel ordre faut-il appliquer les trois étapes ?

- [ ] Découper, stabiliser, renforcer le domaine
- [ ] Renforcer le domaine, découper, stabiliser
- [x] Stabiliser, renforcer le domaine, découper
- [ ] Découper, renforcer le domaine, stabiliser

> **Stabiliser** (build et déploiement automatisés, frameworks à jour, tests) coûte peu et rapporte vite. **Renforcer
> le domaine** rapproche le code du langage métier. **Découper** est le plus long et le plus cher. Commencer par le
> découpage fait brûler le budget.

---
type: single
timer: 20
difficulty: hard
tags: [legacy, mmi]
---

## Sur le Modularity Maturity Index (MMI), noté de 0 à 10, à partir de quelle note un système est-il bien modularisé ?

- [ ] 4
- [ ] 6
- [x] 8
- [ ] 10

> De 0 à 4 : big ball of mud. De 4 à 8 : architecture en couches sans découpage par domaine. **Au-dessus de 8** :
> modules orientés domaine. Plus de 300 systèmes ont été mesurés, ce qui transforme un débat d'opinions en débat de
> chiffres.

---
type: single
timer: 20
difficulty: medium
tags: [legacy, ddd]
---

## Pour trouver les frontières des bounded contexts du terminal à conteneurs de Hambourg, quelle heuristique a été utilisée ?

- [x] Les frontières se trouvent là où le travail change de main
- [ ] Un contexte par table de la base de données
- [ ] Un contexte par équipe de développement
- [ ] Les frontières suivent les dossiers du code existant

> L'atelier se fait avec les experts métier, **sans regarder le logiciel existant**, en Domain Storytelling. Quatre
> contextes en sont sortis : livraison par camion, opérations de yard, storage planning et chargement du navire.

---
type: single
timer: 20
difficulty: easy
tags: [voix, agents]
---

## Quelle latence vise un agent vocal speech-to-speech pour se rapprocher d'une conversation humaine ?

- [ ] 3 à 5 secondes
- [ ] 1,5 à 2 secondes
- [x] 300 à 600 millisecondes
- [ ] Moins de 10 millisecondes

> Les vieux serveurs vocaux à touches répondaient en 3 à 5 secondes. Le speech-to-speech tombe à **300 à 600 ms**,
> mais il coûte 2 à 3 fois plus cher qu'une cascade (reconnaissance vocale, LLM, synthèse) et reste difficile à
> monitorer.

---
type: single
timer: 20
difficulty: medium
tags: [voix, video]
---

## Combien de vidéos personnalisées du Père Noël de Bouygues Telecom ont été générées l'an dernier ?

- [ ] 12 000
- [ ] 120 000
- [x] 1,2 million
- [ ] 12 millions

> **1,2 million** de vidéos. La campagne tourne depuis 7 ans, et la modération en temps réel y est cruciale : vulgarité
> au lancement, puis sujets géopolitiques, puis élection présidentielle.

---
type: single
timer: 20
difficulty: medium
tags: [service-public, ia]
---

## À la Région Île-de-France, comment ont été traités les agents qui appelaient déjà des API de modèles externes ?

- [ ] Leurs accès ont été coupés
- [ ] Ils ont reçu un rappel à l'ordre de la DSI
- [x] Ils ont été institués « Data AI Builders », rattachés à un harnais qui sécurise leurs pratiques
- [ ] Ils ont été recrutés dans une équipe de développeurs internes

> Plutôt que de combattre le **shadow AI**, la Région a fait de ces early adopters des builders qui prototypent des MVP
> en quelques jours. Elle ne bloque pas non plus les chats externes par défaut, pour ne pas freiner l'innovation.

---
type: single
timer: 20
difficulty: hard
tags: [service-public, modeles]
---

## Quand les développeurs de RATP Smart Systems ont noté à l'aveugle des revues de code faites par différents modèles, qui a gagné ?

- [ ] Le dernier Opus, le plus avancé
- [x] Un modèle trois fois moins cher que le dernier Opus
- [ ] Un modèle open-weight hébergé en interne
- [ ] Les revues humaines, loin devant tous les modèles

> Le gagnant coûtait **trois fois moins cher** que le dernier Opus. Constat partagé : les modèles les plus avancés
> créent parfois plus de problèmes qu'ils n'en résolvent. Aujourd'hui, chaque token consommé doit prouver son utilité.

---
type: single
timer: 20
difficulty: medium
tags: [medias, ia]
---

## Selon la table ronde sur les médias, quelle part des Français s'informe d'abord sur les réseaux sociaux ?

- [ ] Un dixième
- [x] Un cinquième
- [ ] La moitié
- [ ] Les trois quarts

> **Un Français sur cinq**. Les algorithmes d'engagement favorisant les contenus polémiques, certains médias ont même
> changé leur ligne éditoriale (Facebook Files). Les synthèses IA comme AI Overview font en plus chuter les clics.

---
type: multiple
timer: 30
difficulty: medium
tags: [medias, chartes]
---

## Lesquelles sont des lignes rouges des rédactions pour l'IA ? (sélectionnez 3)

- [x] Ne pas faire écrire le cœur de l'article par l'IA
- [x] Pas de « vraies fausses » images ou vidéos, même pour illustrer
- [ ] Ne jamais utiliser l'IA pour proposer des titres SEO
- [x] Un journaliste ne prête pas sa voix à un contenu généré

> Le Parisien utilise l'IA pour les **titres SEO** et les chapeaux, ou pour rattacher photos et vidéos à l'article, mais
> le cœur de l'article reste écrit par la rédaction. Règle commune : ne jamais présenter du synthétique comme réel.

---
type: single
timer: 20
difficulty: medium
tags: [memoire, ia]
---

## Dans le talk sur la continuité du travail avec l'IA, quelle distinction est au cœur du propos ?

- [ ] Le prompt et le contexte
- [x] Les traces du travail (conversations) et l'état du travail (décisions valables aujourd'hui)
- [ ] Le modèle local et le modèle cloud
- [ ] Le code et la documentation

> Les conversations éparpillées entre ChatGPT, Claude et Gemini ne disent pas « j'en suis où, et pourquoi ? ». L'**état
> de reprise** est une mémoire vivante : ce qui est décidé, pourquoi, ce qui a changé et ce qui reste ouvert. D'où un
> état du projet et un **registre de décisions** référencés dans les instructions des assistants.

---
type: single
timer: 20
difficulty: hard
tags: [memoire, llm]
---

## Que désigne l'effet « Lost in the Middle » cité pendant ce talk ?

- [ ] Un agent qui abandonne une tâche à mi-parcours
- [x] Une information placée au milieu d'un long contexte est moins bien retrouvée par le LLM
- [ ] Un développeur qui perd le fil entre deux outils d'IA
- [ ] Un modèle qui oublie la moitié de son entraînement

> Les LLM retrouvent moins bien (environ **22 %** de perte citée) ce qui se trouve au milieu d'un long contexte. C'est
> une des raisons pour lesquelles un fichier de décisions trop verbeux finit par mal se lire.

---
type: single
timer: 20
difficulty: medium
tags: [securite, agents]
---

## Quel protocole a été présenté pour faire valider par un humain une opération sensible déclenchée par un agent ?

- [ ] SAML
- [ ] OAuth Implicit Flow
- [x] CIBA (Client Initiated Backchannel Authorization)
- [ ] LDAP

> **CIBA** envoie la demande de validation sur un autre canal (notification mobile, OTP, authenticator) et découple
> l'action de l'agent de la décision humaine, ce qui permet d'établir la responsabilité. Un peu comme un 3DS déclenché
> par le back-office.

---
type: single
timer: 20
difficulty: medium
tags: [securite, agents]
---

## Quelle règle simple a été proposée pour décider si un humain doit rester dans la boucle d'un agent ?

- [ ] Toujours un humain, quelle que soit l'action
- [ ] Jamais d'humain, l'autonomie est la seule cible
- [x] Si l'action est réversible, pas besoin d'humain dans la boucle
- [ ] Un humain seulement le vendredi et avant une mise en production

> **Réversible, pas d'humain ; irréversible, validation humaine.** Côté responsabilité, « ce n'est pas moi, c'est
> Claude » n'est pas acceptable : l'ingénieur reste responsable de ses changements, et l'accountable final est celui
> qui valide et lance l'agent.

---
type: single
timer: 20
difficulty: medium
tags: [build-vs-buy, agents]
---

## Dans le talk « construire ou acheter », combien d'outils internes Brad laisse-t-il en partant, après avoir tout reconstruit avec l'IA ?

- [ ] 7, avec un seul système de login
- [x] 47, avec 47 systèmes de login
- [ ] 470, sans aucun login
- [ ] Aucun, tout a été remplacé par un seul agent

> **47 outils, 47 logins**, dont un auquel personne ne peut se connecter. Morale : le code est devenu bon marché, mais
> pas le logiciel (tout ce qui entoure le code). La réponse se trouve entre « tout construire » et « tout acheter » :
> le vendeur fournit le core, le client et ses agents construisent le produit dans un contrat typé.

---
type: single
timer: 20
difficulty: easy
tags: [souverainete]
---

## Dans la table ronde sur la souveraineté, à quoi la dépendance technologique est-elle comparée ?

- [x] À la dette technique
- [ ] À une assurance
- [ ] À un abonnement de salle de sport
- [ ] À une fuite de données

> Comme la **dette technique**, on vit longtemps avec, jusqu'à ce que la facture de renouvellement révèle le coût de ne
> pas avoir le choix. Elle se traite petit à petit, pas en big bang : à chaque renouvellement, regarder sincèrement
> s'il existe une alternative européenne.
