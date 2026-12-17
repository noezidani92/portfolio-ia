# Météo USA · Où pleut-il le plus souvent ?

**Noé Zidani · Projet individuel de statistiques exploratoires**

[Voir les graphiques et le code](notebooks/analyse.ipynb) · [Ouvrir dans Google Colab](https://colab.research.google.com/github/noezidani92/portfolio-ia/blob/main/notebooks/analyse.ipynb)

## Les données

Chaque ligne correspond à une ville et à une date. Le fichier contient 3 650 relevés dans dix villes américaines, de juillet 2014 à juin 2015. Les 3 650 lignes sont conservées. Un jour humide est un jour avec plus de 0 mm de précipitations, pluie ou neige.

## Trois questions

| Question | Chiffres obtenus |
|---|---|
| Où compte-t-on le plus de jours humides ? Où tombe-t-il le plus d’eau ? | Indianapolis, 141 jours. Houston, 1 640,84 mm. |
| Le nombre de jours humides et le total en millimètres varient-ils ensemble ? | Corrélation de Pearson de 0,85 sur dix villes. |
| Quel est l’écart moyen de température entre jours humides et jours secs ? | +0,03 °C en faisant la moyenne des dix écarts. |

![Précipitations par ville sur douze mois](figures/precipitations.png)

**Lecture à rédiger** · Compare deux villes en millimètres et explique ce que le graphique montre.

## Limites à expliquer

Les relevés couvrent dix villes et une seule année. Que peut-on en déduire pour le reste des États-Unis ou pour les autres années ?

## Relancer le notebook

Dans Colab, clique sur **Tout exécuter**. Les cellules utilisent les résultats des blocs précédents.

Pour travailler sur ordinateur avec Jupyter, ouvre un terminal et lance ces commandes.

```bash
git clone https://github.com/noezidani92/portfolio-ia.git
cd portfolio-ia
python -m pip install -r requirements.txt
python -m jupyter lab notebooks/analyse.ipynb
```

## Travail et aide reçue

Projet individuel. ChatGPT a aidé à préparer le dépôt, à proposer les questions, à adapter et simplifier le code, à vérifier les résultats et à préparer le README. Les interprétations, les justifications et les limites restent à rédiger personnellement. Préciser les propositions conservées après relecture.

## Sources

- [Fiche du cours](catalogue/meteo_usa/FICHE.md) et [modèle de Thiago Lefebure](https://github.com/thiagolefebure/stats-exploratoires-modele).
- FiveThirtyEight. *What 12 Months Of Record-Setting Temperatures Looks Like Across The U.S.*, [relevés de Weather Underground](https://github.com/fivethirtyeight/data/tree/master/us-weather-history). [Licence CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

[Version avec les exercices bonus](https://github.com/noezidani92/portfolio-ia/blob/a48149716b7d9897e4e9245190c033c0f9ed9192/notebooks/analyse.ipynb) · [Autre projet sur l’IA](Projet_IA.md)
