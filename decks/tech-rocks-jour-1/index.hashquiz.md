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

- [x] Sécurité, complémentarité et confiance
- [ ] Préparation, budget et matériel lourd
- [ ] Vitesse, courage et goût du risque
- [ ] Leadership, discipline et autonomie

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

- [ ] L'insouciance
- [ ] La témérité
- [ ] L'excitation
- [x] L'appréhension

> La peur paralyse, l'**appréhension** rend vigilant et concentré. Il a fait ce choix après une mauvaise note à
> l'école, et l'a gardé jusque sous la banquise.

---
type: single
timer: 20
difficulty: medium
tags: [keynote, risque]
---

## Coincés dans la glace en kayak au Groenland, quel piège l'explorateur et son coéquipier ont-ils identifié ?

- [ ] Un matériel trop lourd pour naviguer entre les blocs de glace
- [ ] Une carte périmée qui ignorait la glace qui couvrait les fjords
- [x] Le danger progressif, quand tout va bien et qu'on baisse la garde
- [ ] Un désaccord entre coéquipiers sur l'itinéraire à suivre

> Tout allait bien, alors ils se sont engagés dans les fjords sans vigilance, jusqu'à se retrouver bloqués à 100 m de
> la côte. La leçon : **se méfier quand tout va bien**, car le risque progressif endort l'attention.

---
type: single
timer: 20
difficulty: hard
tags: [keynote, equipe]
---

## Pourquoi les stages de sélection des expéditions durent-ils plus de 15 jours ?

- [ ] Il faut ce temps pour apprendre la plongée sous glace
- [x] Il faut 10 à 15 jours pour s'habituer à un nouveau milieu
- [ ] Il faut ce temps pour perdre du poids avant le départ
- [ ] C'est la durée minimale exigée par l'assurance polaire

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

- [ ] Un monolithe découpé proprement en couches techniques
- [ ] Une base de données sans index ni clés étrangères
- [ ] Un microservice devenu trop gros pour une seule équipe
- [x] Un système si emmêlé qu'aucune classe n'en sort seule

> Exemple montré : 463 classes en 10 composants, avec tant de dépendances que le centre du graphe est presque noir.
> Résultat : chaque fonctionnalité coûte plus cher que la précédente et personne n'ose toucher au cœur du système.

---
type: single
timer: 30
difficulty: hard
tags: [legacy, architecture]
---

## Pour transformer un legacy, dans quel ordre faut-il appliquer les trois étapes ?

- [x] Stabiliser, renforcer le domaine, découper
- [ ] Découper, stabiliser, renforcer le domaine
- [ ] Renforcer le domaine, découper, stabiliser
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

- [ ] Un contexte par table de la base de données
- [x] Là où le travail change de main entre les acteurs
- [ ] Un contexte par équipe de développement existante
- [ ] Les dossiers et les paquets du code existant

> L'atelier se fait avec les experts métier, **sans regarder le logiciel existant**, en Domain Storytelling. Quatre
> contextes en sont sortis : livraison par camion, opérations de yard, storage planning et chargement du navire.

---
type: single
timer: 20
difficulty: easy
tags: [voix, agents]
---

## Quelle latence vise un agent vocal speech-to-speech pour se rapprocher d'une conversation humaine ?

- [x] 300 à 600 ms
- [ ] 1 500 à 2 000 ms
- [ ] 3 000 à 5 000 ms
- [ ] 10 à 50 ms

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

- [ ] 12 000 vidéos
- [ ] 120 000 vidéos
- [ ] 12 millions de vidéos
- [x] 1,2 million de vidéos

> **1,2 million** de vidéos. La campagne tourne depuis 7 ans, et la modération en temps réel y est cruciale : vulgarité
> au lancement, puis sujets géopolitiques, puis élection présidentielle.

---
type: single
timer: 20
difficulty: medium
tags: [service-public, ia]
---

## À la Région Île-de-France, comment ont été traités les agents qui appelaient déjà des API de modèles externes ?

- [ ] Leurs accès aux API ont été coupés par la DSI
- [ ] Ils ont reçu un rappel à l'ordre de la direction
- [x] Ils sont devenus des « Data AI Builders » encadrés
- [ ] Ils ont rejoint une équipe de développeurs internes

> Plutôt que de combattre le **shadow AI**, la Région a fait de ces early adopters des builders qui prototypent des MVP
> en quelques jours. Elle ne bloque pas non plus les chats externes par défaut, pour ne pas freiner l'innovation.

---
type: single
timer: 20
difficulty: hard
tags: [service-public, modeles]
---

## Quand les développeurs de RATP Smart Systems ont noté à l'aveugle des revues de code faites par différents modèles, qui a gagné ?

- [x] Un modèle trois fois moins cher que le dernier Opus
- [ ] Le dernier Opus, le modèle le plus avancé du test
- [ ] Un modèle open-weight hébergé dans leur propre cloud
- [ ] Les relectures humaines, loin devant les modèles

> Le gagnant coûtait **trois fois moins cher** que le dernier Opus. Constat partagé : les modèles les plus avancés
> créent parfois plus de problèmes qu'ils n'en résolvent. Aujourd'hui, chaque token consommé doit prouver son utilité.

---
type: single
timer: 20
difficulty: medium
tags: [medias, ia]
---

## Selon la table ronde sur les médias, quelle part des Français s'informe d'abord sur les réseaux sociaux ?

- [ ] Un sur dix
- [x] Un sur cinq
- [ ] Un sur deux
- [ ] Trois sur quatre

> **Un Français sur cinq**. Les algorithmes d'engagement favorisant les contenus polémiques, certains médias ont même
> changé leur ligne éditoriale (Facebook Files). Les synthèses IA comme AI Overview font en plus chuter les clics.

---
type: multiple
timer: 30
difficulty: medium
tags: [medias, chartes]
---

## Lesquelles sont des lignes rouges des rédactions pour l'IA ? (sélectionnez 3)

- [x] Pas d'IA pour écrire le cœur même de l'article publié
- [x] Pas de vraies fausses images, même pour illustrer
- [ ] Pas d'IA pour proposer des titres SEO ou des chapeaux
- [x] Pas de voix de journaliste sur du contenu généré

> Le Parisien utilise l'IA pour les **titres SEO** et les chapeaux, ou pour rattacher photos et vidéos à l'article, mais
> le cœur de l'article reste écrit par la rédaction. Règle commune : ne jamais présenter du synthétique comme réel.

---
type: single
timer: 20
difficulty: medium
tags: [memoire, ia]
---

## Dans le talk sur la continuité du travail avec l'IA, quelle distinction est au cœur du propos ?

- [ ] Le prompt envoyé et le contexte fourni au modèle
- [ ] Le modèle exécuté en local et le modèle cloud
- [ ] Le code produit et sa documentation technique
- [x] Les traces du travail et l'état du travail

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

- [ ] Un agent qui abandonne sa tâche à mi-parcours
- [x] Le LLM retrouve mal une info noyée dans le contexte
- [ ] Un développeur qui perd le fil entre ses outils d'IA
- [ ] Un modèle qui oublie une partie de son entraînement initial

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
- [ ] LDAP
- [x] CIBA
- [ ] OAuth Implicit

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

- [x] Un humain seulement si l'action est irréversible
- [ ] Un humain toujours, quelle que soit l'action menée
- [ ] Un humain jamais, l'autonomie totale est la cible
- [ ] Un humain seulement pour chaque mise en production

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

- [ ] 7 outils et 7 logins
- [ ] 12 outils et un seul login
- [x] 47 outils et 47 logins
- [ ] Aucun, un seul agent fait tout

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

- [ ] À une assurance habitation
- [x] À la dette technique
- [ ] À un abonnement mensuel
- [ ] À une fuite de données

> Comme la **dette technique**, on vit longtemps avec, jusqu'à ce que la facture de renouvellement révèle le coût de ne
> pas avoir le choix. Elle se traite petit à petit, pas en big bang : à chaque renouvellement, regarder sincèrement
> s'il existe une alternative européenne.
