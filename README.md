# Plateforme décisionnelle - FormaSup Auvergne

Présentation de la plateforme de données et de pilotage de FormaSup Auvergne, que j'ai **reprise de ma prédécesseure** pendant mon stage (avril 2026) et que j'**administre et fais évoluer** depuis, dans le cadre de mon alternance (Data, BI et DevOps).

Je ne suis pas le concepteur initial de cette plateforme. Mon travail consiste à la faire tourner, la fiabiliser et l'enrichir, et à monter en compétences sur une infrastructure déjà en place.

Ce dépôt est une **présentation du projet**, pas son code. Il ne contient aucune donnée réelle, aucun identifiant, aucun paramètre de connexion ni élément interne de l'entreprise. Le code et les données restent sur l'infrastructure privée de FormaSup.

## Le besoin

FormaSup Auvergne gère des contrats d'apprentissage pour plusieurs établissements partenaires de l'enseignement supérieur. La plateforme répond à un objectif de pilotage : partir des données de gestion et aboutir à des tableaux de bord fiables, consultables par chaque partenaire sur son propre périmètre.

## L'architecture

La chaîne de données est conteneurisée et déployée automatiquement. Voici sa structure, celle que j'exploite au quotidien.

```mermaid
flowchart LR
    A[Base de gestion<br/>MariaDB] -->|ETL Python<br/>par lots, la nuit| B[Zone de préparation<br/>PostgreSQL]
    B -->|Nettoyage, déduplication,<br/>enrichissement INSEE / SIRET| C[Entrepôt de données<br/>PostgreSQL]
    C -->|Vues et indicateurs métier| D[Apache Superset<br/>Tableaux de bord]
    D -->|Accès par rôle,<br/>cloisonné par partenaire| E[Établissements<br/>partenaires]
```

Les grandes étapes :

1. **Extraction** : récupération des données depuis la base de gestion (MariaDB), par lots, de nuit.
2. **Préparation** : chargement dans une zone de staging PostgreSQL, puis nettoyage et déduplication (par exemple le dédoublonnage des entreprises sur le SIRET), avec un mode "à blanc" pour vérifier avant d'écrire.
3. **Enrichissement** : complétion des données entreprises via les API INSEE et SIRET.
4. **Modélisation** : un entrepôt de données (schémas dédiés, vues et indicateurs métier) qui porte les règles de calcul.
5. **Restitution** : tableaux de bord Apache Superset, avec un cloisonnement des accès par partenaire pour que chacun ne voie que son périmètre.

## Les indicateurs métier

Le pilotage de l'apprentissage repose sur des indicateurs précis, calculés dans l'entrepôt :

- taux de rupture (calculé sur les totaux, jamais en moyenne de taux) ;
- taux de féminisation ;
- part des publics en situation de handicap (RQTH) ;
- niveau de prise en charge des contrats (NPEC) ;
- âge moyen, répartition par niveau de diplôme, par région et par OPCO.

## La stack technique

| Domaine | Outils |
|---|---|
| Restitution / BI | Apache Superset |
| Entrepôt de données | PostgreSQL |
| ETL | Python (extraction, nettoyage, enrichissement API) |
| Conteneurisation | Docker, Docker Compose |
| Intégration et déploiement | GitLab CI/CD |
| Sécurité | durcissement du serveur, contrôle d'accès par rôle |

## Mon rôle

J'ai repris cette plateforme en cours de route. Concrètement, ce que je fais dessus :

- **Administration et exploitation** : faire tourner l'infrastructure Docker, gérer les accès, surveiller les traitements nocturnes.
- **Fiabilisation** : corriger et améliorer la qualité des données, diagnostiquer les incidents, sécuriser les traitements.
- **Évolution** : ajouter des indicateurs et des tableaux de bord selon les besoins des partenaires.
- **Documentation** : reprendre et compléter la documentation technique, pour que la plateforme reste maintenable après moi, comme elle me l'a été.

## Ce que ça m'apporte

Je suis arrivé sur ce poste sans maîtriser toute la stack, et je l'ai apprise sur une infrastructure réelle et en production. C'est une vision concrète d'un système décisionnel de bout en bout : de la donnée de gestion jusqu'au tableau de bord d'un partenaire, en passant par la qualité des données, la modélisation d'un entrepôt, la conteneurisation et le déploiement automatisé. C'est le fil conducteur de mon orientation vers l'ingénierie informatique.

## Note de confidentialité

Les intitulés, l'architecture et la stack présentés ici le sont à un niveau général, à des fins de présentation de compétences. Aucune donnée d'apprenti, d'entreprise ou de partenaire, aucun identifiant et aucun paramètre technique sensible ne figure dans ce dépôt.
