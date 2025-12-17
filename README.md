## Contexte du projet

La ville de Seattle s’est fixé pour objectif d’atteindre la neutralité carbone à l’horizon 2050. Dans ce cadre, elle analyse de manière approfondie la consommation énergétique et les émissions de CO₂ des bâtiments non résidentiels.

Des relevés détaillés ont été réalisés en 2016 par les agents de la ville. Ces mesures étant coûteuses à collecter, l’enjeu est d’exploiter les données existantes afin de prédire la consommation totale d’énergie (et éventuellement les émissions de CO₂) de bâtiments pour lesquels ces informations ne sont pas encore disponibles.

Les prédictions reposent exclusivement sur des données structurelles et contextuelles des bâtiments, telles que :
- la surface et la taille des bâtiments,
- les types d’usage,
- l’année de construction,
- la localisation géographique,
- les caractéristiques générales du bâti.

Ce projet s’inscrit dans une démarche professionnelle complète de data science, allant de l’analyse exploratoire à la restitution des résultats, avec une attention particulière portée à la qualité des données et à l’interprétabilité des modèles.

---

## Étapes du projet

### Étape 1 — Analyse exploratoire
Explorer le jeu de données afin de comprendre sa structure, identifier les bâtiments pertinents, analyser les distributions des variables, détecter les valeurs aberrantes et choisir la variable cible du modèle.

### Étape 2 — Feature engineering
Créer des variables explicatives pertinentes à partir des données existantes (structure du bâtiment, usages, localisation, temporalité), tout en évitant le data leakage et en conservant une logique métier.

### Étape 3 — Préparation des features pour la modélisation
Nettoyer et transformer les données pour les rendre exploitables par les algorithmes de machine learning : gestion des valeurs extrêmes, encodage des variables catégorielles, mise à l’échelle des variables numériques si nécessaire.

### Étape 4 — Comparaison de modèles supervisés
Tester et comparer plusieurs modèles de régression (linéaires et non linéaires) en utilisant une séparation train-test et la validation croisée, avec des métriques d’évaluation adaptées telles que le R² et la MAE.

### Étape 5 — Optimisation et interprétation du modèle
Optimiser le modèle retenu à l’aide d’une recherche d’hyperparamètres (GridSearchCV), puis analyser l’importance des variables afin d’identifier les principaux facteurs influençant la consommation énergétique.

### Étape 6 — Formalisation des résultats
Présenter les résultats dans un support de présentation clair et structuré, incluant le contexte du projet, les enseignements de l’analyse exploratoire, la démarche de modélisation, les performances des modèles et une interprétation orientée métier des résultats.
