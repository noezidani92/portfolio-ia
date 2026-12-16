# Une IA plus chère code-t-elle mieux ?

**Noé Zidani · Portfolio Data & IA**

[Ouvrir dans Google Colab](https://colab.research.google.com/github/noezidani92/portfolio-ia/blob/main/IA_et_code.ipynb) · [Lire le notebook](IA_et_code.ipynb) · [Voir le CSV](aider.csv)

GPT-5 (high) réussit **88 %** des exercices pour **29,08 $**. Avec un coût de **146,32 $**, o3-pro (high) obtient **84,9 %**. Que montre le reste du classement ?

![Coût et réussite des IA sur les exercices Aider](apercu.png)

## Premiers pas avec Python

Dans Colab, cliquer sur ▶ à côté de n’importe quel graphique, ou sur **Tout exécuter** pour afficher les six. Chaque bloc fonctionne seul. Le notebook lit le CSV directement sur GitHub. Une connexion Internet suffit dans Colab.

1. Lire les trois premières lignes avec pandas et garder les tests complets.
2. Calculer la moyenne, le maximum et la médiane.
3. Dessiner des barres, un histogramme et une boîte à moustaches.
4. Comparer prix et score avec un nuage de points, une droite et une carte de chaleur.
5. Chercher le meilleur score pour deux dollars ou moins.

## Résultat

Parmi les 69 configurations du [classement Aider Polyglot](https://aider.chat/docs/leaderboards/) du 20 novembre 2025, 63 ont passé les 225 exercices. Parmi elles, 45 ont un coût positif renseigné. La corrélation entre prix et réussite vaut **+0,53** sur ces 45 configurations. Les tarifs sont historiques et les réglages varient selon les tests.

[Consulter la version avancée avec les 11 graphiques et le simulateur](https://github.com/noezidani92/portfolio-ia/blob/f3e6650dd5ff3dde862f268ba788847c777c7c31/IA_et_code.ipynb)
