# Analyse des habitudes d'écoute Spotify (Power BI)

## Problématique
Comprendre les habitudes d'écoute musicale d'un utilisateur Spotify : quels artistes, albums et titres sont les plus écoutés, comment l'écoute évolue dans le temps, et quelle proportion des écoutes va jusqu'au bout (skip vs écoute complète).

## Données
Historique d'écoute personnel exporté depuis Spotify (`spotify_history.csv`, environ 21 Mo), contenant les pistes jouées, artistes, albums, plateformes et horodatages. Les données ont été nettoyées et modélisées dans Power BI.

## Méthode
- Import et nettoyage des données d'écoute dans Power BI (Power Query)
- Modélisation des tables (artistes, albums, pistes, dates d'écoute)
- Création de mesures DAX (nombre d'écoutes, top artistes/albums/titres, taux de skip)
- Construction d'un tableau de bord interactif (`projet 3.pbix`) avec visuels sur le top des artistes, albums et morceaux
- Synthèse des résultats dans une présentation (`Spotify Analysis.pptx`)

## Résultats
Le tableau de bord met en évidence les artistes, albums et titres les plus écoutés ainsi que les tendances d'écoute dans le temps (voir les visuels `.png` inclus : top artistes, top albums, top morceaux). Voir le rapport/la présentation inclus pour le détail des résultats.

## Reproduire
```bash
Ouvrir le fichier "projet 3.pbix" dans Power BI Desktop.
Si nécessaire, mettre à jour la source de données vers "spotify_history.csv" inclus dans ce dépôt.
```
