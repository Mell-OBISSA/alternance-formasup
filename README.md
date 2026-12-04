# Plateforme décisionnelle - FormaSup Auvergne

Présentation de la plateforme de données et de pilotage que je conçois et administre chez FormaSup Auvergne, d'abord pendant mon stage (avril à juillet 2026), puis dans le cadre de mon alternance (Data, BI et DevOps).

Ce dépôt est une **présentation du projet**, pas son code. Il ne contient aucune donnée réelle, aucun identifiant, aucun paramètre de connexion ni élément interne de l'entreprise. Le code et les données restent sur l'infrastructure privée de FormaSup.

## Le besoin

FormaSup Auvergne gère des contrats d'apprentissage pour plusieurs établissements partenaires de l'enseignement supérieur. Les données étaient dispersées et difficiles à exploiter pour le pilotage. L'objectif : construire une chaîne complète qui part des données de gestion et aboutit à des tableaux de bord fiables, consultables par chaque partenaire sur son propre périmètre.

## L'architecture

J'ai mis en place une chaîne de données de bout en bout, conteneurisée et déployée automatiquement.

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
4. **Modélisation** : construction d'un entrepôt de données (schémas dédiés, vues et indicateurs métier) qui porte les règles de calcul.
5. **Restitution** : tableaux de bord Apache Superset, avec un cloisonnement des accès par partenaire pour que chacun ne voie que son périmètre.

## Les indicateurs métier

Le pilotage de l'apprentissage repose sur des indicateurs précis, calculés de façon rigoureuse dans l'entrepôt :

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

- Conception et construction de la chaîne complète (ETL, entrepôt, tableaux de bord) pendant le stage.
- Administration et évolution de la plateforme en alternance : ajout d'indicateurs, maintenance de l'infrastructure Docker, gestion des accès, fiabilisation des données.
- Référent technique interne et rédaction de la documentation de reprise, pour que la plateforme reste maintenable après moi.

## Ce que ce projet m'a apporté

Une vision complète d'un système décisionnel réel : de la donnée brute de gestion jusqu'au tableau de bord utilisé par un partenaire, en passant par la qualité des données, la modélisation d'un entrepôt, la conteneurisation et le déploiement automatisé. C'est le fil conducteur de mon projet d'orientation vers l'ingénierie informatique.

## Note de confidentialité

Les intitulés, l'architecture et la stack présentés ici le sont à un niveau général, à des fins de présentation de compétences. Aucune donnée d'apprenti, d'entreprise ou de partenaire, aucun identifiant et aucun paramètre technique sensible ne figure dans ce dépôt.
