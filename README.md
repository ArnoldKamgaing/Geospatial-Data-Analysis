# Geospatial Data Analysis

Analyse géospatiale et cartographie de la population de grandes villes mondiales.

**Projet universitaire — UQTR | Science des données**

## Objectif

Transformer des données tabulaires en données géographiques, analyser la population des villes et les associer à des polygones de frontières nationales par jointure spatiale.

## Démarche

1. Charger et nettoyer les données CSV avec Pandas : valeurs manquantes, populations non positives et coordonnées invalides.
2. Calculer les statistiques descriptives de population.
3. Créer des géométries ponctuelles avec GeoPandas et Shapely.
4. Harmoniser les systèmes de coordonnées (WGS 84 / EPSG:4326).
5. Réaliser une jointure spatiale de type `within` entre les villes et les frontières.
6. Visualiser les villes sur une carte, avec taille et couleur des points proportionnelles à la population (couleur sur une échelle logarithmique).
7. Vérifier la qualité des données et de la jointure par des tests unitaires.

## Résultats du notebook universitaire

| Indicateur | Résultat |
|---|---:|
| Observations initiales | 100 |
| Observations conservées | 99 |
| Villes associées à un polygone | 95 / 99 |
| Taux de correspondance spatiale | 96,0 % |
| Population médiane | 8 970 014 |
| Tests Pandas | 3/3 validés |
| Tests GeoPandas | 4/4 validés |

Ces résultats proviennent des sorties enregistrées dans le notebook universitaire ; ils n'ont pas été recalculés dans ce dépôt.

## Limites et reproductibilité

- Quatre villes n'ont pas été associées à un polygone.
- Le shapefile utilisé ne contenait que des géométries, sans noms de pays : la correspondance spatiale ne permet donc pas de confirmer le nom du pays.
- Le notebook d'origine dépend de fichiers locaux sur Google Drive. Les jeux de données ne sont pas inclus dans ce dépôt.
- La population correspond aux valeurs du jeu de données étudié, pas à des estimations démographiques actuelles.

## Technologies

Python · Pandas · GeoPandas · Shapely · Matplotlib · Jupyter / Google Colab

## Sources citées dans le travail universitaire

- [Simplemaps — World Cities Database](https://simplemaps.com/data/world-cities)
- [Opendatasoft — World Administrative Boundaries](https://public.opendatasoft.com/explore/dataset/world-administrative-boundaries/export/)

## English summary

Academic geospatial analysis project covering data cleaning, population statistics, spatial joins, coordinate reference systems and thematic mapping. The recorded notebook outputs show 99 valid city records, a 96% spatial polygon match rate and seven passing unit tests. The original data files are not included, and these results have not been independently reproduced in this repository.

[Retour au portfolio](https://github.com/ArnoldKamgaing)
