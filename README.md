# Accès à la lecture et territoires : Centre-Val de Loire, Guadeloupe, La Réunion

<img width="2000" height="1124" alt="Poster" src="https://github.com/user-attachments/assets/9306e9c0-f844-4239-87a1-d67c8aa33090"/>

Projet réalisé en 2025 pour le Challenge Data et Territoires (CY Tech et Sciences Po Saint-Germain-en-Laye).

## Question

Comment expliquer les disparités de politiques de démocratisation de la lecture dans des régions marginalisées ?

## Mon rôle

Seule analyste de données d'une équipe de 10 étudiants (droit, économie, relations internationales), j'ai coordonné la partie data : exploration et nettoyage des données, analyse statistique, visualisations et cartes du poster.

## Résultats

| Région | Bibliothèques pour 100 000 habitants |
|---|---|
| Centre-Val de Loire | 33 |
| Guadeloupe | 11 |
| La Réunion | 9 |

* Le nombre d'entrées en bibliothèque par habitant diffère significativement entre les régions (test de Kruskal-Wallis, puis test de Dunn).
* En Outre-mer, les équipements se concentrent sur le littoral, au détriment des zones intérieures.
* Ces écarts s'expliquent par des facteurs économiques, mais aussi par des logiques historiques et postcoloniales d'aménagement du territoire.

## Méthode

1. `01_apercu_donnees.Rmd` : exploration et données manquantes
2. `02_nettoyage.Rmd` : nettoyage et découpage par région
3. `03_analyse_statistique.Rmd` : tests statistiques
4. `04_visualisations.Rmd` : graphiques
5. `05_cartographie.ipynb` : cartes des bibliothèques et des librairies

## Outils

R (dplyr, ggplot2, rstatix, FSA) et Python (pandas, Geopandas, Matplotlib)

## Données

Données ouvertes : base des lieux et équipements culturels et bibliothèques des collectivités territoriales (data.gouv), liste des librairies. Le fichier `offre_culturelle.csv`, utilisé par les notebooks 01 et 02, n'est pas inclus dans le dépôt.

## Équipe

* Data analyste : Naïma Beck
* Graphistes : Rosana Bidet, Méline Mazuy
* Sociologues et rédaction : Inès Azouaoui, Dilba Han, Gaspard Thomas-Colignon, Carla Etcheverry, Alexandre Courtas
* Chargées de projet : Romane Hoarau, Maé Mairesse

## Licence

Projet académique sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
