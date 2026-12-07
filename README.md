# Prédiction du churn client (télécom)

Projet de machine learning : prédire si un client d'un opérateur télécom va quitter l'entreprise, pour pouvoir lui proposer une offre avant qu'il parte.

Ilyas SAMIR, étudiant ingénieur en Business Intelligence et Data Science (ISMAGI, Rabat)

## Données

- Telco Customer Churn (IBM), 7043 clients et 21 colonnes
- Colonne à prédire : Churn (Yes / No)
- 73 % des clients restent et 27 % partent, donc les données ne sont pas équilibrées

## Étapes

1. Nettoyage : TotalCharges était en texte à cause de valeurs vides. Je l'ai convertie en nombre et j'ai supprimé les 11 lignes vides. J'ai aussi supprimé customerID.
2. Analyse des données avec des graphiques (countplot et histplot) pour voir quels clients partent.
3. Préparation : encodage avec get_dummies, séparation train/test avec stratify, scaling.
4. Modèles : régression logistique, arbre de décision, Random Forest et KNN, comparés avec la validation croisée.
5. Comme les données ne sont pas équilibrées, j'ai utilisé class_weight="balanced", ce qui a beaucoup amélioré le recall.

## Résultats

| Modèle | Recall sans balanced | Recall avec balanced | F1 avec balanced |
|---|---|---|---|
| Régression logistique | 0.55 | 0.80 | 0.63 |
| Arbre de décision | 0.37 | 0.79 | 0.62 |
| Random Forest | 0.31 | 0.81 | 0.61 |
| KNN | 0.53 | - | 0.54 |

Modèle choisi : régression logistique avec balanced (meilleur F1, simple et facile à expliquer).

Sur le jeu de test, il trouve 298 clients sur les 374 qui sont partis (recall 0.80), contre 215 pour le premier modèle (recall 0.57). La précision est de 0.49.

## Ce que montrent les données

- Les clients avec un contrat mensuel partent beaucoup plus (environ 43 %) que ceux avec un contrat d'un ou deux ans.
- Plus le prix mensuel est élevé, plus les clients partent.
- Les nouveaux clients partent plus que les anciens.
- Les clients sans support technique partent plus.

## Recommandations

- Proposer une offre pour que les clients mensuels passent à un contrat annuel.
- Revoir le prix des offres les plus chères.
- Suivre les nouveaux clients pendant les premiers mois.
- Utiliser le modèle chaque mois pour repérer les clients à risque.

## Outils

Python, pandas, scikit-learn, seaborn, matplotlib, Google Colab

## Utilisation

Ouvrir Prediction_Churn_Telecom.ipynb dans Google Colab et lancer toutes les cellules. Les données sont chargées directement depuis le lien public d'IBM.
