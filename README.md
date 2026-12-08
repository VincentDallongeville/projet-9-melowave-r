# Projet 9 – MeloWave : audit du catalogue musical

Projet de la formation Data Analyst d'OpenClassrooms, réalisé avec R et Quarto.

## Contexte

MeloWave est un service de streaming musical fictif. L'objectif est d'auditer la qualité de son catalogue de morceaux avant toute analyse : repérer les doublons, les valeurs manquantes et les incohérences, puis documenter chaque décision de nettoyage.

## Avancement

- [x] Mission 1 : audit et nettoyage du catalogue de morceaux
- [ ] Mission 2 : séries temporelles et autres fichiers (à venir)

## Données

- Fichier : `spotify-tracks-dataset-detailed.csv`
- Taille : 114 000 lignes, 20 colonnes, 114 genres
- Source : fichiers fournis par OpenClassrooms dans le cadre du projet 9 de la formation DataAnalyst

Les données ne sont pas versionnées dans ce dépôt (dossiers `data_raw/` et `data_clean/` ignorés). Pour relancer le notebook, place le CSV dans `data_raw/`.

## Principaux résultats de la mission 1

- 451 lignes retirées : copies strictement identiques en trop et durées nulles, soit 113 549 lignes conservées.
- Les valeurs manquantes sont conservées et ne sont écartées que dans les analyses qui ont besoin des champs concernés.
- Un même morceau peut apparaître dans plusieurs genres : 89 740 identifiants `track_id` distincts, dont 16 299 répétés (jusqu'à 9 lignes). Chaque ligne correspond à un couple (`track_id`, `track_genre`).
- 720 identifiants ont plusieurs valeurs de popularité selon le genre. Pour 105 d'entre eux, la valeur 0 coexiste avec une valeur positive.

## Méthode

- Les sources brutes ne sont jamais modifiées.
- Les anomalies sont signalées par des indicateurs (flags) avant toute exclusion, et chaque décision est documentée.
- Aucune ligne n'est supprimée sans être comptée et justifiée.

## Structure du dépôt

- `notebooks/analyse_exploratoire.qmd` : notebook Quarto (source)
- `notebooks/analyse_exploratoire.html` : rendu HTML
- `data_raw/` : données brutes (non versionnées)
- `data_clean/` : données nettoyées (non versionnées)
- `projet9_streaming_musical.Rproj` : projet RStudio

## Outils

R, RStudio, Quarto, tidyverse (dplyr, ggplot2), Git et GitHub.

## Reproduire l'analyse

1.  Cloner le dépôt.
2.  Placer le CSV dans `data_raw/`.
3.  Ouvrir `projet9_streaming_musical.Rproj` dans RStudio.
4.  Rendre `notebooks/analyse_exploratoire.qmd` avec Quarto.
