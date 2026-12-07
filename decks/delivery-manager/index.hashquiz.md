---
title: Delivery manager, quel est ton niveau ?
description: >
  Teste ton niveau de delivery manager en 15 questions tirées au sort parmi 31 : agilité,
  planification et estimation, risques, dépendances, métriques de flux (lead time, throughput,
  DORA), parties prenantes, mises en production, incidents et frameworks à l'échelle.
theme: default
author: Maxime Lenne
tags: [delivery, agile, planification, metriques, risques, release, incident, scaling]
solo: true
max-questions: 15
---

---
type: single
timer: 20
difficulty: easy
tags: [agile]
---

## En Scrum, qui est responsable de l'ordre de priorité du Product Backlog ?

- [ ] Le Scrum Master
- [x] Le Product Owner
- [ ] Le delivery manager
- [ ] Les développeurs, par vote

> Le **Product Owner** est le seul responsable du Product Backlog et de son ordre. Il peut se faire aider, mais
> c'est lui qui tranche. Le Scrum Master facilite, il ne priorise pas.

---
type: single
timer: 20
difficulty: easy
tags: [agile]
---

## À quoi sert la Definition of Done ?

- [ ] Lister les tâches de chaque développeur pour le sprint
- [ ] Fixer la date de fin du projet
- [x] Partager les critères qu'un incrément doit remplir pour être considéré terminé
- [ ] Décrire les critères d'acceptation propres à une user story

> La **Definition of Done** est commune à tout le travail de l'équipe (tests, revue, documentation, déploiement…).
> Les critères d'acceptation, eux, sont propres à chaque story.

---
type: single
timer: 20
difficulty: easy
tags: [agile]
---

## Quel est l'objectif premier d'une rétrospective ?

- [ ] Présenter l'incrément aux parties prenantes
- [ ] Réestimer le backlog restant
- [ ] Identifier qui a ralenti l'équipe pendant le sprint
- [x] Améliorer la façon de travailler de l'équipe

> La rétrospective porte sur le **comment** : process, outils, collaboration. Elle débouche sur quelques actions
> d'amélioration concrètes. La démonstration de l'incrément, c'est la Sprint Review.

---
type: single
timer: 20
difficulty: easy
tags: [agile, kanban]
---

## En Kanban, à quoi sert une limite de WIP ?

- [x] Plafonner le nombre d'éléments en cours pour finir avant de commencer
- [ ] Fixer le nombre maximum de personnes dans l'équipe
- [ ] Limiter le nombre de user stories dans le backlog
- [ ] Imposer une durée maximale à chaque tâche

> La limite de **WIP** (*Work In Progress*) réduit le multitâche, fait apparaître les goulets d'étranglement et
> raccourcit les délais : *stop starting, start finishing*.

---
type: single
timer: 20
difficulty: easy
tags: [metriques]
---

## Que mesure le throughput (débit) d'une équipe ?

- [ ] Le nombre de points estimés au début du sprint
- [x] Le nombre d'éléments terminés par unité de temps
- [ ] Le temps moyen passé sur une tâche
- [ ] Le nombre de bugs remontés en production

> Le **throughput** compte les éléments livrés par semaine ou par sprint. Il ne demande aucune estimation, ce qui
> en fait une base solide pour les prévisions.

---
type: single
timer: 20
difficulty: easy
tags: [estimation]
---

## Pourquoi tout le monde révèle sa carte en même temps au Planning Poker ?

- [ ] Pour gagner du temps
- [ ] Pour que le Scrum Master puisse faire la moyenne
- [x] Pour éviter que les premiers avis n'influencent les autres (effet d'ancrage)
- [ ] Parce que les estimations sont anonymes

> Révéler en même temps limite l'**ancrage** et fait apparaître les écarts. Ce sont les écarts qui comptent :
> le plus haut et le plus bas expliquent leur estimation, et l'équipe découvre ce qu'elle n'avait pas vu.

---
type: single
timer: 20
difficulty: easy
tags: [parties-prenantes]
---

## Dans une matrice RACI, que désigne le « A » ?

- [ ] Celui qui réalise la tâche (Assigned)
- [x] Celui qui rend des comptes et valide le résultat (Accountable)
- [ ] Celui qui doit être averti (Aware)
- [ ] Celui qui approuve le budget (Approver)

> **R**esponsible réalise, **A**ccountable rend des comptes, **C**onsulted donne son avis, **I**nformed est tenu
> au courant. Il ne doit y avoir qu'un seul « A » par tâche.

---
type: single
timer: 20
difficulty: easy
tags: [risques]
---

## Que contient un registre RAID ?

- [ ] Ressources, Actions, Indicateurs, Délais
- [ ] Releases, Anomalies, Incidents, Déploiements
- [x] Risques, Hypothèses, Problèmes, Dépendances
- [ ] Rôles, Accès, Interfaces, Documents

> **RAID** = *Risks, Assumptions, Issues, Dependencies*. Certaines équipes remplacent *Assumptions* par
> *Actions*. Un risque peut arriver, un problème (*issue*) est déjà là.

---
type: single
timer: 20
difficulty: easy
tags: [release]
---

## Quel est l'intérêt principal d'un feature flag ?

- [ ] Accélérer la compilation du code
- [ ] Remplacer les tests automatisés
- [x] Séparer le déploiement du code de l'activation de la fonctionnalité
- [ ] Marquer les fonctionnalités dans le backlog

> Un **feature flag** permet de mettre en production du code désactivé, puis de l'activer pour une partie des
> utilisateurs ou de le couper instantanément sans redéployer.

---
type: single
timer: 20
difficulty: easy
tags: [incident]
---

## Quel est le principe d'un postmortem « blameless » ?

- [ ] Ne pas écrire de compte rendu pour ne vexer personne
- [ ] Désigner un responsable, mais sans sanction
- [x] Chercher les causes dans le système et le process plutôt qu'un coupable
- [ ] Laisser le client rédiger l'analyse

> Le postmortem **sans blâme** part du principe que chacun a agi au mieux avec l'information disponible. Sans
> peur d'être pointé du doigt, les gens racontent ce qui s'est vraiment passé.

---
type: single
timer: 25
difficulty: medium
tags: [metriques]
---

## Quelle est la différence entre lead time et cycle time ?

- [ ] Ce sont deux noms pour la même mesure
- [x] Le lead time part de la demande, le cycle time du début du travail
- [ ] Le lead time compte les jours ouvrés, le cycle time les jours calendaires
- [ ] Le lead time mesure une équipe, le cycle time une personne

> Le **lead time** est ce que vit le client : de la demande (ou de l'engagement) à la livraison. Le **cycle
> time** ne commence qu'au démarrage du travail. L'écart entre les deux, c'est le temps d'attente en amont.

---
type: single
timer: 30
difficulty: medium
tags: [metriques]
---

## Une équipe a en moyenne 30 éléments en cours et en termine 10 par semaine. Quel est son lead time moyen ?

- [ ] 1 semaine
- [x] 3 semaines
- [ ] 10 semaines
- [ ] 30 semaines

> **Loi de Little** : temps de traversée moyen = WIP moyen ÷ débit moyen, soit 30 ÷ 10 = 3 semaines. Pour
> raccourcir les délais sans aller plus vite, il suffit de réduire le WIP.

---
type: single
timer: 25
difficulty: medium
tags: [metriques]
---

## Laquelle de ces mesures ne fait PAS partie des indicateurs DORA ?

- [ ] La fréquence de déploiement
- [ ] Le délai de mise en production d'un changement
- [ ] Le taux d'échec des changements
- [x] La vélocité de l'équipe

> Les métriques **DORA** mesurent la performance de livraison : fréquence de déploiement, lead time des
> changements, taux d'échec des changements et temps de rétablissement. La vélocité n'en fait pas partie.

---
type: single
timer: 25
difficulty: medium
tags: [estimation]
---

## Pourquoi ne faut-il pas comparer la vélocité de deux équipes ?

- [ ] Parce que la vélocité est confidentielle
- [x] Parce que chaque équipe calibre ses points à sa manière
- [ ] Parce que la vélocité ne compte que les bugs
- [ ] Parce qu'elle n'est valable que sur un seul sprint

> Les story points sont une échelle **relative et propre à chaque équipe**. Comparer ou viser une vélocité
> pousse à gonfler les estimations, sans livrer plus.

---
type: single
timer: 25
difficulty: medium
tags: [estimation, planification]
---

## Que montre le « cône d'incertitude » ?

- [ ] Que les projets agiles n'ont pas besoin d'estimations
- [ ] Que les retards s'accumulent en fin de projet
- [x] Que l'incertitude des estimations diminue à mesure que le projet avance
- [ ] Que plus l'équipe est grande, plus l'estimation est précise

> Au tout début, une estimation peut être fausse d'un facteur 4 dans un sens comme dans l'autre. L'écart se
> resserre au fil des décisions et des livraisons : on réestime à mesure qu'on apprend.

---
type: single
timer: 25
difficulty: medium
tags: [planification]
---

## Que permet une prévision Monte-Carlo basée sur le débit historique ?

- [ ] Garantir une date de livraison fixe
- [x] Donner une probabilité de finir avant une date (par exemple 85 %)
- [ ] Estimer chaque story en heures
- [ ] Remplacer le backlog par un diagramme de Gantt

> La méthode simule des milliers de futurs possibles à partir du **débit réel** passé. On obtient une
> fourchette avec des probabilités : « 50 % de chances d'ici le 10, 85 % d'ici le 24 ».

---
type: single
timer: 25
difficulty: medium
tags: [planification]
---

## Un projet est en retard. Que dit la loi de Brooks si on y ajoute des développeurs ?

- [ ] Le projet rattrape son retard proportionnellement
- [ ] Rien ne change
- [x] Le projet prend encore plus de retard
- [ ] La qualité augmente mais pas la vitesse

> **Loi de Brooks** (*The Mythical Man-Month*, 1975) : ajouter des personnes à un projet en retard le retarde
> davantage, à cause de l'intégration des nouveaux et de la communication qui augmente.

---
type: single
timer: 25
difficulty: medium
tags: [dependances, planification]
---

## Qu'est-ce que le chemin critique d'un projet ?

- [ ] La liste des tâches les plus risquées
- [x] La plus longue suite de tâches dépendantes, qui fixe la durée minimale du projet
- [ ] Les tâches confiées aux meilleurs experts
- [ ] Le parcours de validation par la direction

> Toute tâche du **chemin critique** a une marge nulle : un jour de retard dessus, c'est un jour de retard sur
> la livraison. C'est là qu'il faut concentrer la surveillance des dépendances.

---
type: single
timer: 25
difficulty: medium
tags: [risques]
---

## Souscrire une assurance ou sous-traiter une partie à prix ferme correspond à quelle réponse au risque ?

- [ ] Éviter
- [ ] Atténuer
- [x] Transférer
- [ ] Accepter

> **Transférer** le risque, c'est en confier l'impact à un tiers (assureur, fournisseur au forfait). Éviter
> supprime la cause, atténuer réduit la probabilité ou l'impact, accepter consiste à vivre avec.

---
type: single
timer: 25
difficulty: medium
tags: [parties-prenantes]
---

## Une partie prenante a beaucoup de pouvoir mais peu d'intérêt pour ton projet. Que fais-tu ?

- [ ] La gérer de près, avec des points hebdomadaires détaillés
- [x] La garder satisfaite, sans la surcharger d'informations
- [ ] La tenir simplement informée par la newsletter
- [ ] L'ignorer, elle ne s'implique pas

> Dans la grille **pouvoir / intérêt** (Mendelow) : fort pouvoir et faible intérêt = *keep satisfied*. Fort
> pouvoir et fort intérêt = gérer de près. Faible pouvoir et fort intérêt = tenir informé.

---
type: single
timer: 25
difficulty: medium
tags: [release]
---

## Qu'est-ce qu'un déploiement canary ?

- [ ] Un déploiement fait uniquement la nuit
- [x] Une nouvelle version d'abord exposée à une petite part des utilisateurs
- [ ] Une copie complète de la production pour les tests
- [ ] Un retour arrière automatique vers la version précédente

> Le **canary** expose la nouvelle version à quelques pourcents du trafic, surveille les indicateurs, puis
> élargit progressivement. Le blue/green, lui, bascule tout le trafic d'un environnement complet à l'autre.

---
type: single
timer: 25
difficulty: medium
tags: [incident]
---

## Pendant un incident majeur, quel est le rôle de l'Incident Commander ?

- [ ] Corriger le bug lui-même le plus vite possible
- [x] Coordonner la réponse : rôles, décisions et communication
- [ ] Trouver le responsable de l'incident
- [ ] Rédiger le postmortem pendant l'incident

> L'**Incident Commander** ne met pas les mains dans le code : il répartit les rôles, arbitre (rollback ou
> correctif ?), rythme les points et s'assure que la communication sort vers les parties prenantes.

---
type: single
timer: 30
difficulty: medium
tags: [dependances]
---

## Quelle approche réduit le plus durablement les dépendances entre équipes ?

- [ ] Ajouter un comité de coordination hebdomadaire
- [ ] Faire un Gantt détaillé de toutes les équipes
- [x] Organiser des équipes alignées sur un flux de valeur, avec toutes les compétences
- [ ] Ajouter une marge de sécurité à chaque estimation

> Les réunions et les plannings **gèrent** les dépendances, une organisation en équipes autonomes de bout en bout
> (les *stream-aligned teams* de Team Topologies) les **supprime** à la source.

---
type: single
timer: 30
difficulty: hard
tags: [metriques]
---

## Un élément a mis 20 jours à être livré, dont 4 jours de travail actif. Quelle est son efficacité de flux ?

- [ ] 4 %
- [x] 20 %
- [ ] 25 %
- [ ] 80 %

> **Efficacité de flux** = temps actif ÷ lead time = 4 ÷ 20 = 20 %. Le reste est de l'attente (revue,
> validation, dépendance…). C'est souvent là, plus que dans le travail lui-même, qu'on gagne du temps.

---
type: single
timer: 30
difficulty: hard
tags: [metriques]
---

## « 85 % de nos éléments sont terminés en 8 jours ou moins. » Sur quoi repose cette promesse ?

- [ ] Sur la moyenne des estimations en story points
- [ ] Sur la vélocité du dernier sprint
- [x] Sur le 85e percentile du cycle time observé
- [ ] Sur la durée du sprint

> C'est une **Service Level Expectation** : on lit le 85e percentile sur le nuage de points des cycle times
> passés. Plus parlant qu'une moyenne, que quelques éléments très longs faussent.

---
type: single
timer: 40
difficulty: hard
tags: [planification]
---

## Avec WSJF (coût du retard ÷ taille), quel élément faut-il faire en premier ?

- [ ] A : coût du retard 20, taille 10
- [x] B : coût du retard 12, taille 3
- [ ] C : coût du retard 30, taille 15
- [ ] D : coût du retard 8, taille 8

> **WSJF** (*Weighted Shortest Job First*) : A = 2, B = 4, C = 2, D = 1. B passe en premier, même si C a le plus
> gros coût du retard : un petit élément de valeur livré tôt rapporte plus vite.

---
type: single
timer: 40
difficulty: hard
tags: [incident, metriques]
---

## Un service a un SLO de disponibilité de 99,9 % sur 30 jours. Quel est son budget d'erreur ?

- [ ] Environ 4 minutes
- [x] Environ 43 minutes
- [ ] Environ 7 heures
- [ ] Environ 3 jours

> 30 jours = 43 200 minutes, et 0,1 % de 43 200 = **43,2 minutes**. Tant que le budget n'est pas consommé, on
> peut livrer vite. Une fois épuisé, la fiabilité passe avant les nouvelles fonctionnalités.

---
type: single
timer: 30
difficulty: hard
tags: [dependances]
---

## Que préconise la « manœuvre de Conway inversée » ?

- [ ] Adapter l'architecture à l'organigramme existant
- [x] Organiser les équipes selon l'architecture logicielle que l'on veut obtenir
- [ ] Inverser l'ordre des dépendances entre services
- [ ] Faire valider l'architecture par toutes les équipes

> La **loi de Conway** dit que les systèmes reflètent la structure de communication de l'organisation. La
> manœuvre inversée s'en sert : on dessine les équipes pour obtenir les frontières techniques visées.

---
type: single
timer: 30
difficulty: hard
tags: [scaling, safe]
---

## Dans SAFe, qu'est-ce qu'un Agile Release Train (ART) ?

- [ ] Le calendrier des mises en production de l'entreprise
- [ ] Une équipe dédiée aux déploiements
- [x] Une équipe d'équipes (environ 50 à 125 personnes) qui planifie et livre au même rythme
- [ ] L'outil de suivi des dépendances entre équipes

> L'**ART** regroupe les équipes d'un même flux de valeur. Elles planifient ensemble lors du **PI Planning**,
> au début de chaque *Program Increment* de 8 à 12 semaines, et rendent visibles leurs dépendances.

---
type: single
timer: 30
difficulty: hard
tags: [scaling, less]
---

## Dans LeSS, combien de Product Owners pour 5 équipes qui travaillent sur le même produit ?

- [x] Un seul, avec un seul Product Backlog
- [ ] Un par équipe
- [ ] Un par équipe, plus un Chief Product Owner
- [ ] Aucun, les équipes priorisent elles-mêmes

> **LeSS** (*Large-Scale Scrum*) garde un seul Product Owner et un seul Product Backlog pour jusqu'à 8 équipes.
> Le PO se concentre sur la priorisation, les équipes clarifient le détail directement avec les utilisateurs.

---
type: single
timer: 30
difficulty: hard
tags: [scaling]
---

## Dans le « modèle Spotify », qu'est-ce qu'un chapter ?

- [ ] Une équipe pluridisciplinaire autonome
- [ ] Un groupe de squads travaillant sur le même domaine
- [x] Les personnes d'une même compétence, réparties dans les squads d'une tribu
- [ ] Une communauté d'intérêt ouverte à toute l'entreprise

> Squad = l'équipe, tribu = un groupe de squads, **chapter** = le métier (les testeurs d'une tribu, par
> exemple, souvent avec un chapter lead), guilde = une communauté ouverte à tous. Spotify lui-même a
> rappelé que ce n'était pas un framework à copier.
