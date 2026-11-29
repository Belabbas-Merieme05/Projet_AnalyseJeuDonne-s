# Projet : Analyse et Exploration des Données – Superstore

 ## 1. Présentation du projet
Ce projet consiste à réaliser une analyse exploratoire d'un jeu de données commercial (Sample Superstore) à l'aide du langage Python.
L'objectif principal est d'étudier les ventes, les profits, les remises et les performances commerciales afin d'identifier les tendances et de comprendre les facteurs qui influencent la rentabilité de l'entreprise.

 ## 2. Objectifs du projet

- Explorer et comprendre la structure du jeu de données.
- Vérifier la qualité des données.
- Nettoyer et préparer les données pour l'analyse.
- Analyser les ventes et les profits.
- Étudier les performances par catégorie, région et segment de clientèle.
- Examiner l'impact des remises sur la rentabilité.
- Identifier les tendances saisonnières et annuelles.
- Présenter les résultats à travers des visualisations.

 ## 3. Présentation du Dataset
Le projet utilise le jeu de données Sample_Superstore.csv, qui contient des informations relatives aux commandes, aux clients, aux produits, aux ventes, aux remises et aux bénéfices d'une entreprise commerciale.
Ce dataset permet d'analyser les performances commerciales de l'entreprise et d'identifier les facteurs qui influencent les ventes et la rentabilité.

#### 3.1. Caractéristiques du dataset
Le dataset contient initialement :
Nombre de lignes : 9 994.
Nombre de colonnes : 19.
Période étudiée : du 03 janvier 2014 au 30 décembre 2017.
Format du fichier : CSV.
Les principales variables du dataset sont les suivantes :

### 1. Variables relatives aux commandes :
Row ID : identifiant unique de chaque ligne.
Order ID : identifiant de la commande.
Order Date : date de la commande.
Ship Date : date d'expédition.
Ship Mode : mode d'expédition.

### 2. Variables relatives aux clients :
Customer ID : identifiant du client.
Segment : catégorie du client.

### 3. Variables géographiques :
Country : pays.
City : ville.
State : État.
Region : région géographique.

### 4. Variables relatives aux produits :
Product ID : identifiant du produit.
Category : catégorie du produit.
Sub-Category : sous-catégorie du produit.
Product Name : nom du produit.

### 5. Variables commerciales et financières :
Sales : montant des ventes.
Quantity : quantité de produits vendus.
Discount : taux de remise accordé.
Profit : bénéfice ou perte réalisé.

## 4. Environnement et bibliothèques utilisées
Le projet a été réalisé avec Python et les bibliothèques suivantes :
- **Pandas :** manipulation et analyse des données.
- **NumPy :** opérations numériques.
- **Matplotlib :** création de graphiques.
- **Seaborn :** amélioration de la présentation des visualisations.

## 5. Exploration et préparation des données
La première étape consiste à charger le fichier CSV et à examiner sa structure à l'aide de `head()`, `shape` et `info()`.
Ensuite, la qualité des données est vérifiée :
- Aucune valeur manquante n'a été détectée.
- Un doublon a été identifié en excluant la colonne Row ID.

Les opérations de préparation réalisées sont :
- Conversion des colonnes Order Date et Ship Date au format datetime.
- Suppression de la ligne dupliquée.
- Extraction de l'année et du mois à partir de la date de commande.
- Création d'une nouvelle variable Saison.
Après nettoyage, le dataset contient 9 993 lignes.

## 6. Analyse exploratoire des données
Plusieurs analyses ont été réalisées :

### 6.1 Analyse globale
Les indicateurs globaux obtenus sont :
- Chiffre d'affaires : 2 296 919,49 $.
- Profit total : 286 409,08 $.
- Marge globale : 12,47 %.

### 6.2 Analyse par catégorie
- La catégorie Technology réalise le profit le plus élevé avec 145 454,95 $.
- La catégorie Office Supplies réalise 122 490,80 $ de profit.
- La catégorie Furniture présente une marge relativement faible de 2,49 %.

![Ventes, profit et marge par catégorie](figures/fig1_categories.png)

### 6.3 Analyse par sous-catégorie

Les sous-catégories les plus rentables sont :
- Copiers : 55 617,82 $.
- Phones : 44 515,73 $.
- Accessories : 41 936,64 $.

Les sous-catégories présentant des pertes sont :
- Tables : -17 725,48 $.
- Bookcases : -3 472,56 $.
- Supplies : -1 189,10 $.

![Profit par sous-catégorie](figures/fig2_sous_categories.png)

### 6.4 Analyse par segment de clientèle
Le segment Consumer réalise le chiffre d'affaires le plus élevé avec 1 161 401,34 $.
Le segment Home Office présente la meilleure marge, avec 14,05 %.

### 6.5 Analyse par région
La région West réalise le profit le plus élevé avec 108 418,45 $.
La région Central présente la marge la plus faible avec 7,92 %.

![Ventes, profit et remise moyenne par région](figures/fig3_regions.png)

### 6.6 Analyse de l'impact des remises
L'analyse montre que les remises élevées peuvent avoir un effet négatif sur la rentabilité.
Les transactions sans remise génèrent un profit total de 320 987,60 $.
En revanche, les transactions avec une remise supérieure à 40 % enregistrent une perte de 99 558,59 $.

![Profit total selon la tranche de remise](figures/fig4_remises.png)

### 6.7 Analyse temporelle et saisonnière
L'analyse porte sur les ventes et les profits par mois et par année.
Les résultats montrent une progression du chiffre d'affaires annuel :
- 2014 : 483 966,13 $.
- 2015 : 470 532,51 $.
- 2016 : 609 205,60 $.
- 2017 : 733 215,26 $.
Le mois de novembre présente le chiffre d'affaires mensuel le plus élevé.

![Ventes et profit par mois, part du chiffre d'affaires par saison](figures/fig5_saisonnalite.png)

## 7. Visualisation des données
Plusieurs graphiques ont été réalisés avec Matplotlib :
- Ventes et profits par catégorie : `figures/fig1_categories.png`.
- Profit par sous-catégorie : `figures/fig2_sous_categories.png`.
- Ventes et profits par région : `figures/fig3_regions.png`.
- Profit selon les tranches de remise : `figures/fig4_remises.png`.
- Évolution des ventes et des profits par mois, et répartition du chiffre d'affaires par saison : `figures/fig5_saisonnalite.png`.
Les graphiques sont enregistrés dans le dossier `figures/`.

## 8. Conclusion générale

Cette analyse exploratoire a permis de mieux comprendre les performances commerciales du dataset Sample Superstore.
Les résultats montrent que la catégorie Technology contribue fortement au profit global, tandis que la catégorie Furniture présente une rentabilité plus faible.
L'étude des remises révèle également que les réductions importantes peuvent entraîner des pertes considérables.
Enfin, l'analyse temporelle montre une évolution positive du chiffre d'affaires entre 2014 et 2017.
Ce projet démontre l'importance de l'analyse des données pour comprendre les performances commerciales et faciliter la prise de décision.
