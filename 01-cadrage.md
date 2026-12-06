# Note de cadrage — L'énergie des données

**Version :** 1.0  
**Date :** décembre 2026  
**Statut :** document de cadrage initial

## 1. Contexte

Dans le cadre d'un observatoire européen fictif, on souhaite faire un état des lieux du secteur électrique et de la place des énergies renouvelables au cours des dix dernières années.

L'objectif de cet observatoire serait de pouvoir, à terme, étudier les possibilités et les coûts de la transition énergétique en Europe en s'appuyant sur des données ouvertes réelles.

La réalisation de ces études nécessite en amont la constitution d'un patrimoine de données fiable, comparable, actualisé et documenté.

## 2. Problématique

Les données relatives au secteur énergétique proviennent de différents producteurs. Elles peuvent présenter des différences dans leur définition, leur méthode de production, leur couverture géographique et temporelle ou encore leur fréquence de mise à jour.

Il est donc nécessaire de réfléchir à la manière dont ces données peuvent être utilisées dans le cadre d'une même étude, mais également à leur qualité et à la gestion de leur cycle de vie.

**Comment structurer et gouverner un patrimoine de données électriques européennes provenant de sources ouvertes multiples afin d'en maîtriser la qualité, la comparabilité et la traçabilité, et ainsi permettre leur exploitation dans les études relatives à la transition énergétique ?**

## 3. Objectifs du projet

- Recenser et évaluer les sources de données répondant aux besoins métiers de l'observatoire.
- Harmoniser les données géographiques, temporelles et énergétiques afin de permettre leur comparaison.
- Définir les exigences de qualité adaptées aux usages métiers et mesurer la conformité des données à ces exigences.
- Assurer la documentation et la traçabilité des sources et des transformations.
- Définir les responsabilités, les règles de gestion et les processus nécessaires au maintien de la qualité des données dans le temps, notamment concernant leur mise à jour et leur versionnement.

## 4. Parties prenantes

Les principales parties prenantes identifiées dans le cadre de ce projet sont :

- L'observatoire européen, qui assure le pilotage des études et la gouvernance des données.
- Les experts du secteur énergétique, qui apportent leur connaissance du domaine et participent à la définition des besoins et des règles métiers.
- Les analystes et les utilisateurs de la donnée.
- Les différents métiers de la Data, qui interviennent dans la gestion, l'intégration, la qualité et la documentation des données.
- Les décideurs européens, qui pourraient utiliser les résultats des études.
- Ember et Our World in Data, qui mettent à disposition les jeux de données.
- L'ONU, qui fournit notamment une nomenclature géographique permettant la standardisation des données.

Les responsabilités des différents acteurs seront précisées au cours du projet.

L'observatoire et son organisation interne sont fictifs. Les organismes mettant à disposition les données sont en revanche bien réels.

## 5. Périmètre fonctionnel

### Périmètre inclus

- **Périmètre géographique :** pays européens selon la classification ONU M49.
- **Périmètre temporel :** de 2016 à 2025, sur des données annuelles.
- **Domaine :** production électrique.
- **Granularité cible :** pays, année et source d'énergie, à confirmer après exploration des données.
- **Indicateurs métiers :** production électrique totale, production par source d'énergie, production renouvelable et part des énergies renouvelables dans la production électrique.
- **Sources principales :** Ember et Our World in Data.
- **Référentiel géographique :** ONU M49.
- **Usages métiers :** comparaison entre les pays, étude des mix électriques et suivi de leur évolution dans le temps.

Le périmètre géographique et temporel pourra être amené à évoluer selon les données réellement disponibles.

### Périmètre exclu

Dans un premier temps, le projet ne concerne que la production électrique, qu'elle soit d'origine renouvelable ou non renouvelable.

Les autres usages de l'énergie, les coûts de production, les coûts d'investissement ainsi que les projections et les scénarios économiques ne seront pas traités.

L'objectif n'est donc pas de chiffrer directement la transition énergétique, mais de travailler sur la constitution et la gestion du patrimoine de données qui pourrait alimenter ces études.

## 6. Livrables attendus

Plusieurs livrables seront réalisés progressivement pour répondre à la problématique du projet :

**01 — Un catalogue de données et un glossaire métier**

L'objectif est de recenser les données disponibles, de documenter leurs caractéristiques et de définir les différents concepts métiers utilisés dans le cadre du projet. L'utilisation d'OpenMetadata est notamment envisagée.

**02 — Un observatoire de la qualité des données**

Il s'agit de construire un tableau de bord sous Power BI permettant de visualiser et de suivre la qualité des données utilisées, plutôt que les seules performances énergétiques des pays.

**03 — Un référentiel harmonisé**

Construction d'un référentiel commun, de tables de correspondance et de règles de consolidation permettant l'utilisation de données issues de différentes sources.

**04 — Une cartographie du Data Lineage**

Documentation de l'origine des données, des transformations réalisées et des éventuelles dépendances entre les différentes sources.

**05 — Un dispositif de gouvernance opérationnelle**

Définition des responsabilités, des règles métiers, des processus de gestion des anomalies et des modalités de mise à jour et de maintien de la qualité des données.

**06 — Un dossier stratégique**

Bilan du projet, identification des limites, recommandations et proposition d'une feuille de route pour la gestion du patrimoine de données.

L'ensemble de ces travaux sera documenté progressivement sur GitHub.

## 7. Contraintes et hypothèses

### Contraintes

- Le temps consacré au projet : environ 40 heures de réalisation dans le cadre d'une formation personnelle de 120 heures réparties sur 20 semaines.
- L'utilisation prioritaire d'outils gratuits.
- L'utilisation de données accessibles publiquement.
- Le respect des licences relatives à l'utilisation et à la publication des données.
- Le caractère fictif de l'observatoire, qui ne permet pas de mesurer réellement l'utilisation des données et des processus par les différents acteurs métiers.

### Hypothèses

On part du principe que les données disponibles couvrent suffisamment la période et l'espace géographique étudiés pour répondre aux besoins identifiés.

On suppose également que les différentes sources permettent certaines comparaisons, que les nomenclatures peuvent être harmonisées et que les métadonnées existantes permettent de comprendre les méthodes de production des données.

Ces différentes hypothèses devront être vérifiées au cours du projet.

## 8. Registre initial des risques

Plusieurs risques susceptibles d'empêcher de mener à bien le projet ont été identifiés.

**Une couverture historique ou géographique insuffisante.** Certaines comparaisons pourraient ne pas être réalisables. Il faudra donc évaluer la complétude des données et éventuellement rechercher des sources complémentaires.

**La dépendance entre les sources.** Deux organismes peuvent utiliser les données d'un même producteur initial. Il sera donc nécessaire de documenter leur origine et leurs dépendances afin de ne pas considérer à tort ces sources comme indépendantes.

**Des licences incompatibles avec les usages envisagés.** Les conditions de réutilisation et de redistribution devront être vérifiées avant toute publication.

**Des données non accessibles en Open Data.** Certains indicateurs pourraient ne pas être réalisables. Il faudra alors rechercher d'autres sources ou revoir le périmètre de l'étude.

**Des différences de définition entre les producteurs.** L'analyse des métadonnées et la construction d'un glossaire métier devront permettre d'identifier les données réellement comparables.

**Une charge de travail trop importante ou des difficultés liées aux outils.** Le périmètre et les outils utilisés pourront être adaptés au cours du projet selon les difficultés rencontrées.

Ces risques seront évalués et réactualisés au fur et à mesure de l'avancement du projet.

## 9. Critères de réussite

Pour évaluer les résultats du projet, plusieurs critères de réussite sont définis :

- Toutes les sources utilisées sont inventoriées et documentées.
- Chaque observation intégrée au référentiel consolidé possède un identifiant géographique valide.
- 100 % des observations consolidées possèdent une clé métier valide et unique selon la granularité retenue.
- Toutes les règles de qualité retenues sont documentées et associées à un contrôle.
- Chaque indicateur publié possède une définition métier, des sources identifiées et une documentation de ses transformations.
- Toutes les anomalies bloquantes identifiées sont documentées et associées à une décision de traitement ou d'exclusion.
- Tous les KPI du tableau de bord répondent à un besoin métier identifié et disposent d'une formule de calcul documentée.
- L'ensemble des traitements réalisés sur le périmètre pilote est reproductible.

Les seuils de qualité seront définis après un premier audit des données, en fonction de leur qualité réelle et des besoins métiers.

Les livrables devront également être compréhensibles par des personnes non techniques. Les choix réalisés, les arbitrages et les limites rencontrées devront être documentés.

## 10. Prochaines étapes

Le projet se déroule sur une durée de 20 semaines, de décembre 2026 à avril 2027.

- **Décembre :** cadrage, inventaire du patrimoine de données, analyse des besoins et diagnostic de maturité.
- **Janvier :** responsabilités, catalogue, glossaire et règles de qualité.
- **Février :** audit des données, Power BI, référentiels et Data Lineage.
- **Mars :** interopérabilité, mapping, conformité, RGPD et processus de gestion des données.
- **Avril :** gouvernance, stratégie Data, feuille de route et restitution du projet.

Le suivi des différentes tâches sera réalisé dans GitHub Projects.

Cette note de cadrage pourra évoluer selon les résultats des audits et les difficultés rencontrées au cours du projet.
