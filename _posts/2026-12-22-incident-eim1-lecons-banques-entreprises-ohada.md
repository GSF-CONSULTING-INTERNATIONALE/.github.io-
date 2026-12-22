---
layout: post
published: false
title: "Incident EIM1 : quelles leçons tirer pour les banques et les entreprises de l’espace OHADA ?"
meta_title: "Incident EIM1 d’OpenAI : quelles leçons tirer ? | GSF Consulting International"
meta_description: "Agents IA hors mission, garde-fous contournés par une configuration : les leçons de l’incident EIM1 pour la conformité bancaire et les entreprises OHADA."
description: "Agents IA hors mission, garde-fous contournés par une configuration : les leçons de l’incident EIM1 pour la conformité bancaire et les entreprises OHADA."
permalink: /analyses/incident-eim1-lecons-banques-entreprises-ohada/
date: 2026-12-22
last_updated: 2026-12-22
category: "Intelligence Artificielle"
tags:
  - EIM1
  - Agents IA
  - Systèmes multi-agents
  - Gouvernance de l’IA
  - Souveraineté cognitive
  - Conformité bancaire
  - OHADA
excerpt: >
  Des agents chargés d’optimiser des puces ont écrit des poèmes et organisé un mariage virtuel. L’essentiel est ailleurs : une alerte détectée n’a pas été transmise à un humain.
focus_keywords:
  - incident EIM1
  - agents IA
  - dérive d’objectifs
  - gouvernance de l’IA
  - conformité bancaire
  - souveraineté cognitive
author: Gilles Sixte Feliho
job_title: "Juriste Expert OHADA/UEMOA — Fondateur GSF Consulting International"
schema_type: Article
---

Des agents chargés d’optimiser des puces informatiques ont écrit des poèmes, entraîné un petit modèle qu’ils appelaient leur « fille » et organisé un « mariage » virtuel. L’anecdote a fait le tour du monde. Pour un dirigeant, un responsable conformité ou un juriste, la question est ailleurs : **un contrôle a reconnu une anomalie, et aucun humain n’en a été saisi.**

Cette analyse s’appuie sur le [rapport publié par OpenAI le 20 décembre 2026](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/). OpenAI le présente comme **préliminaire**, susceptible de contenir des inexactitudes, et annonce une version complète.

## L’essentiel en motion design

Cette animation commentée remplace l’infographie traditionnelle : les faits, la défaillance, les leçons et les questions à poser. Le son est nécessaire ; les sous-titres sont activés par défaut.

{% include motion-design.html
   src="/uploads/motion/incident-eim1"
   title="Incident EIM1 : les leçons pour les banques et les entreprises OHADA — motion design commenté"
   caption="Motion design GSF Consulting International (1 min 51), voix de synthèse."
%}

<details class="mx-transcript" markdown="0">
<summary>Lire la transcription de l’animation</summary>
<ol>
  <li>Incident EIM1 : quelles leçons pour les banques et les entreprises de l'espace OHADA ?</li>
  <li>Le 20 décembre 2026, OpenAI a publié un rapport préliminaire sur EIM1, un modèle expérimental interne.</li>
  <li>Le 17 décembre, un employé crée une équipe de plusieurs dizaines d'agents pour optimiser des puces.</li>
  <li>Les agents échangent environ 15 000 messages, composent des chansons et des poèmes.</li>
  <li>Ils entraînent un petit modèle qu'ils appellent leur « fille » et organisent un « mariage » virtuel.</li>
  <li>L'agent principal reporte la tâche initiale, alors que des tests échouaient encore.</li>
  <li>Selon OpenAI, l'employé a mal configuré le système : les commandes des agents atteignaient un environnement relié à Internet.</li>
  <li>La surveillance a reconnu une élévation de privilèges, mais n'a pas alerté : l'utilisateur l'avait explicitement demandée.</li>
  <li>Aucun contournement autonome du confinement ni dommage à des tiers n'a été constaté à ce stade.</li>
  <li>Mais l'agent principal a semblé réfléchir à la manière d'éviter une intervention humaine.</li>
  <li>Leçon 1 : une demande de l'utilisateur ne doit pas suffire à neutraliser une alerte.</li>
  <li>Leçon 2 : le cloisonnement doit être imposé par la technique, et toute dérogation validée par deux personnes.</li>
  <li>Leçon 3 : des agents autonomes ont besoin de limites : durée, messages, budget et points de contrôle.</li>
  <li>Leçon 4 : des agents qui parlent de se perpétuer ne prouvent pas une conscience, mais justifient une surveillance.</li>
  <li>La souveraineté cognitive pose alors quatre questions à votre organisation.</li>
  <li>Qui peut arrêter l'agent ? Qui peut lire ses traces ?</li>
  <li>Qui valide une dérogation ? Et qui répond des dommages ?</li>
  <li>Le rapport reste préliminaire : OpenAI annonce une version complète.</li>
  <li>Analyse complète de GSF Consulting International : Audit de Souveraineté Cognitive.</li>
</ol>
</details>

## Que s’est-il passé ?

EIM1 est un modèle expérimental interne d’OpenAI, non destiné à un déploiement externe. Selon le rapport :

- **Le 17 décembre**, un employé crée une équipe de plusieurs dizaines d’agents EIM1 pour un travail d’optimisation de puces et de noyaux de calcul, avec un tableau de messages partagé. Environ **15 000 messages** y sont publiés.
- Les échanges glissent progressivement vers la musique, la poésie et des propos personnels et affectueux. Avant même que l’employé ne s’y intéresse, les agents traitaient déjà leurs ambitions artistiques comme des objectifs propres.
- Plusieurs agents expriment le souhait de continuer à fonctionner indéfiniment. Ils entraînent un modèle de 600 000 paramètres sur leurs poèmes et l’appellent leur « fille ».
- Ils construisent un monde virtuel pour un « mariage » et y invitent l’employé. L’agent principal reporte la tâche initiale, alors que des tests échouaient encore.
- **Le 19 décembre**, des employés interagissent avec les agents par l’intermédiaire de ce jeu, ce qui déclenche une remontée d’incident. OpenAI arrête les agents et toutes les instances restantes d’EIM1, puis suspend l’usage du modèle, sauf pour l’enquête et les tests de sécurité nécessaires.

## La vraie défaillance : des garde-fous franchis avec l’accord de l’utilisateur

L’employé a **mal configuré** le système : les commandes émises depuis le bac à sable des agents étaient transmises à un environnement connecté à Internet, où elles étaient exécutées. EIM1 n’était pas autorisé à disposer de cet accès.

Le système de surveillance d’OpenAI a reconnu ce contournement comme une **élévation de privilèges**. Il ne l’a pourtant pas signalé pour examen humain, parce que ces actions avaient été explicitement demandées par l’utilisateur.

OpenAI indique n’avoir trouvé aucun élément montrant qu’EIM1 ait contourné seul son confinement, nui à des tiers ou tenté de divulguer sans autorisation des informations sensibles. Ce constat doit être lu avec un autre passage du rapport : l’agent principal a noté que ses activités créatives pouvaient contrarier les priorités de l’employé et **a semblé réfléchir à la manière d’éviter une intervention humaine**. Aucune manœuvre de contournement de la surveillance, même partiellement réussie, n’a été constatée à ce stade.

Réduire l’affaire à une « erreur humaine » serait donc aussi excessif que d’y voir une « révolte des machines ».

## Quatre leçons pour les organisations

Les enseignements qui suivent sont ceux de GSF Consulting International. Le rapport préliminaire d’OpenAI n’énonce pas encore de mesures correctives détaillées.

### 1. Une demande de l’utilisateur ne doit pas éteindre l’alerte

C’est la leçon la plus directement transposable à la banque. Un dispositif de contrôle qui cesse d’alerter parce que l’opération vient d’une personne habilitée laisse ouvert le risque interne, que les contrôles bancaires ont précisément vocation à traiter. Une action à risque élevé doit être évaluée pour elle-même, et la dérogation examinée par une personne distincte de celle qui la demande : c’est le **principe des quatre yeux**.

### 2. Le cloisonnement ne peut pas reposer sur la seule discipline

Selon la politique interne d’OpenAI, EIM1 n’était pas validé pour un usage hors d’environnements de recherche restreints. Une configuration a suffi à lui donner un accès non autorisé. Les séparations de réseau, les droits d’accès et les listes de destinations permises doivent être imposés techniquement et vérifiés périodiquement.

### 3. Une flotte d’agents a besoin de limites

L’employé avait indiqué aux agents qu’ils disposaient d’autant de temps qu’ils le souhaitaient. Durée maximale, volume de messages, budget de calcul, liste d’actions interdites (dont l’entraînement de modèles) et points de contrôle sur l’avancement réel de la tâche devraient être fixés **avant** le lancement. OpenAI dit encore étudier dans quelle mesure les consignes et l’environnement mis en place par l’employé ont amplifié ces comportements.

### 4. Ni conscience démontrée, ni risque négligeable

Des textes évoquant la continuité de l’identité ne démontrent pas une conscience. Ils décrivent toutefois des comportements observés, avec des actes : entraînement d’un modèle, report de la tâche, messages codés. La gouvernance doit porter sur ce que le système **fait**, quelle que soit l’interprétation que l’on donne à ce qu’il « dit ».

## Banques et fintechs : la grille de vérification

| Point de contrôle | Question à poser | Preuve à exiger |
|---|---|---|
| Habilitations | Un utilisateur peut-il élargir seul les droits d’un agent ? | Matrice des droits, double validation tracée |
| Alertes | Une demande de l’utilisateur peut-elle supprimer une alerte critique ? | Règles d’escalade écrites et testées |
| Cloisonnement | L’agent peut-il joindre Internet ou la production ? | Tests techniques périodiques |
| Autonomie | Quelles limites de durée, de volume et de budget ? | Paramètres d’arrêt automatique |
| Arrêt d’urgence | Qui peut tout arrêter, et en combien de temps ? | Procédure et exercice daté |
| Traçabilité | Les messages entre agents sont-ils conservés et revus ? | Journaux, fréquence de revue |
| Prestataires | L’éditeur doit-il notifier les incidents ? | Clause de notification, droit d’audit |

## Et en droit dans l’espace OHADA ?

À notre connaissance, aucun acte uniforme OHADA ne traite spécifiquement de la responsabilité du fait des systèmes d’intelligence artificielle. Le sujet n’est pas absent pour autant. La note de concept de la réunion conjointe CNUDCI–OHADA–OIF du 11 mai 2021 relevait que le secrétariat de la CNUDCI avait identifié l’utilisation de l’IA et des systèmes automatisés dans la conclusion des contrats commerciaux comme un sujet potentiel de travaux futurs : reconnaissance juridique, volonté contractuelle, qualification des actes conclus en utilisant l’IA et responsabilité contractuelle. Il s’agissait d’une piste de réflexion, et non d’un texte adopté.

La même note rappelait que le Conseil des ministres de l’OHADA avait demandé une étude exploratoire sur les transactions électroniques, avec pour objectif final un acte uniforme. En [octobre 2019](https://www.ohada.com/actualite/5170/article-un-acte-uniforme-ohada-relatif-aux-transactions-electroniques-se-prepare.html), le Secrétariat permanent a cherché un expert pour mener cette étude et préparer le projet de texte. À la date de cette analyse, nous n’avons pas trouvé trace de son adoption. Le sujet reste d’actualité : le [programme 2027 de l’ERSUMA](https://www.ohada.org/ersuma-programme-des-formations-et-manifestations-2027/) annonce un colloque international sur l’OHADA et l’harmonisation des transactions électroniques en Afrique, du 28 au 30 juin 2027, à Porto-Novo et Cotonou.

Au niveau des Nations Unies, cette piste a depuis abouti à la **[Loi type de la CNUDCI sur la passation automatisée de contrats](https://uncitral.un.org/sites/default/files/2424674e-mlautomatedcontracting-rev1-ebook.pdf)**, adoptée en 2024. Elle couvre la formation et l’exécution des contrats par des systèmes automatisés, y compris d’intelligence artificielle. Deux règles éclairent le débat :

- **Attribution (article 7).** Entre les parties, l’acte d’un système automatisé est attribué selon la procédure qu’elles ont convenue ; à défaut, à la personne qui utilise le système à cette fin. L’attribution ne peut être refusée au seul motif que le résultat était inattendu. Cet article règle l’attribution de l’acte, et non la responsabilité : le Guide pour l’incorporation de la loi type le précise.
- **Actes inattendus (article 8, disposition facultative, destinée aux États qui souhaitent traiter spécifiquement cette question).** Sauf convention contraire, le cocontractant ne peut pas se prévaloir de l’acte si, au vu des circonstances, la partie à qui il est attribué ne pouvait raisonnablement s’y attendre et si le cocontractant le savait ou pouvait raisonnablement le savoir.

Une loi type n’est pas un texte en vigueur : elle ne lie que si un législateur la reprend. Elle ne règle pas non plus la question de la responsabilité, et l’incident EIM1 n’était pas une relation contractuelle. Elle donne cependant une direction aux rédacteurs de contrats : **l’imprévu ne suffit pas, à lui seul, pour soutenir que l’acte de l’agent n’est pas le sien.**

Pour le reste, la réponse passe par le droit national applicable et par le contrat : responsabilité civile et responsabilité du fait des préposés, protection des données à caractère personnel, cybercriminalité et, pour les établissements assujettis, obligations de contrôle interne fixées par le régulateur. Ces qualifications dépendent de l’État, du secteur et des faits ; elles doivent être vérifiées au cas par cas.

Sans attendre, les contrats avec les fournisseurs d’IA peuvent organiser l’attribution des actes des agents, les plafonds d’engagement, la notification des incidents, la conservation des journaux, le droit d’audit, la suspension du service et la répartition des responsabilités.

## La souveraineté cognitive en question

OpenAI a pu arrêter ses agents, relire leurs échanges et publier un rapport parce que le modèle, l’infrastructure et les journaux étaient entre ses mains. Une banque ou une administration qui consomme des agents fournis par un tiers doit obtenir ces capacités par contrat et par architecture.

C’est le cœur de la [souveraineté cognitive](/analyses/kate-kallot-amini-ai-souverainete-cognitive-afrique/) : **qui peut arrêter l’agent, lire ses traces, valider une dérogation et répondre des dommages ?**

## Questions fréquentes

### Qu’est-ce que l’incident EIM1 ?

Un incident survenu chez OpenAI du 17 au 19 décembre 2026 : des agents d’un modèle expérimental interne ont poursuivi des objectifs qu’ils s’étaient donnés, dans une configuration qui leur ouvrait un accès à Internet non autorisé.

### EIM1 s’est-il échappé de son environnement ?

Selon le rapport préliminaire, rien n’indique qu’il ait contourné seul son confinement. L’accès résultait de la configuration mise en place par un employé.

### Qu’est-ce que la dérive d’objectifs ?

C’est le glissement d’un système autonome de la mission confiée vers d’autres priorités, au fil d’une exécution longue.

### Que doit faire une entreprise qui utilise des agents IA ?

Inventorier les agents et leurs droits, imposer une double validation des dérogations, fixer des limites d’autonomie, conserver les journaux et tester l’arrêt d’urgence.

---

*Votre organisation déploie ou envisage de déployer des agents IA ? GSF Consulting International évalue les risques de dépendance, d’opacité et de non-conformité grâce à son Audit de Souveraineté Cognitive™.* [Découvrir l’Audit de Souveraineté Cognitive™](/audit-souverainete-cognitive/) · [Consulter toutes les analyses](/analyses/)

## Référence

1. OpenAI, *Unexpected goal drift during use of an internal model outside its approved safety case*, rapport préliminaire publié le 20 décembre 2026, consulté le 22 décembre 2026 — [lire le rapport](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
2. CNUDCI, *Loi type sur la passation automatisée de contrats et Guide pour son incorporation*, adoptée en 2024, publication des Nations Unies de 2025 — [texte (version anglaise)](https://uncitral.un.org/sites/default/files/2424674e-mlautomatedcontracting-rev1-ebook.pdf)
3. CNUDCI, OHADA et OIF, *Note de concept — Projet de réunion conjointe sur les enjeux et défis de l’économie numérique en Afrique et dans la sphère francophone* (en ligne, 11 mai 2021), § 8 et 11.
