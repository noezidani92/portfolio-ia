# Une IA plus chère code-t-elle mieux ?

**Noé Zidani · Portfolio Data & IA**  
[Lire le notebook](IA_et_code.ipynb) · [Données CSV](aider.csv) · [Source Aider](https://aider.chat/docs/leaderboards/)

![Classement selon le budget](apercu.png)

## Le choix dépend du temps disponible

Pour 2 $ sur l’ensemble des 225 exercices, laisser davantage de temps à l’IA change la configuration qui obtient le meilleur score.

| Temps moyen maximal par exercice | Configuration retenue | Réussite | Coût total | Temps observé |
|---|---|---:|---:|---:|
| 120 s | DeepSeek-V3.2-Exp (Chat) | 70,2 % | 0,88 $ | 104 s |
| 300 s | DeepSeek-V3.2-Exp (Reasoner) | 74,2 % | 1,30 $ | 291,2 s |
| Sans limite de temps ni de budget | GPT-5 (high) | 88,0 % | 29,08 $ | 194 s |

## Méthode

J’ai extrait neuf champs des 69 fiches du classement Polyglot de Paul Gauthier mis à jour le 20 novembre 2025. Les 63 tests complets servent à étudier les scores. La comparaison économique porte sur les 45 tests complets dont le coût est strictement positif. Les 17 zéros et le coût absent restent dans le CSV.

La corrélation de Pearson avec le score passe de 0,532 pour le prix brut à 0,644 pour son logarithme décimal. Les résultats restent dispersés. La frontière de Pareto permet de repérer les options compétitives selon le budget. Les tarifs sont historiques et les conditions varient entre configurations.

## Reproduire

Dans Google Colab, importer le notebook puis choisir **Exécution → Tout exécuter**. Les données y sont intégrées. Modifier les variables `budget` et `temps_max` dans la dernière cellule de code pour explorer un scénario.

En local, avec Python 3.11 ou 3.12 dans un environnement virtuel activé, lancer

```bash
python -m pip install -r requirements.txt
python -m jupyter lab IA_et_code.ipynb
```

Le notebook explique les colonnes, les contrôles de qualité, les onze graphiques, les calculs de corrélation et les limites de l’analyse.

[Ouvrir directement dans Google Colab](https://colab.research.google.com/github/noezidani92/portfolio-ia/blob/main/IA_et_code.ipynb)
