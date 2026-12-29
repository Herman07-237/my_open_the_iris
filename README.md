# My Open The Iris

Classification des espèces d'iris (setosa, versicolor, virginica) à partir de la longueur et de la largeur des sépales et des pétales.

## Démarche

1. Chargement des données (150 fleurs, 4 variables, 3 classes)
2. Résumé statistique
3. Visualisation univariée et multivariée
4. Comparaison de 6 modèles en validation croisée à 10 plis
5. Prédiction sur un jeu de validation de 30 fleurs

## Résultats

| Modèle | Exactitude moyenne (écart-type) |
|---|---|
| SVM | 0,983 (0,033) |
| LinearDiscriminant | 0,975 (0,038) |
| KNeighbors | 0,958 (0,042) |
| DecisionTree | 0,950 (0,055) |
| GaussianNB | 0,950 (0,041) |
| LogisticRegression | 0,933 (0,090) |

Le SVM obtient une exactitude de 0,967 sur le jeu de validation. Les écarts entre les meilleurs modèles sont faibles : ils ne permettent pas de conclure à la supériorité de l'un d'eux. Le score de l'arbre de décision peut varier légèrement d'une exécution à l'autre.

## Utilisation

```bash
pip install pandas matplotlib scikit-learn notebook
jupyter notebook my_open_the_iris.ipynb
```

Une connexion internet est nécessaire pour charger les données.

## Auteur

Herman Aurel Mbatchou Dongmo
