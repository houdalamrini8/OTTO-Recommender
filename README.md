# OTTO – Multi-Objective Recommender System

Prédiction de **clics**, d'**ajouts au panier** et de **commandes** à partir de sessions e-commerce réelles
(compétition Kaggle [OTTO – Multi-Objective Recommender System](https://www.kaggle.com/competitions/otto-recommender-system)).
Pour chacune des 1 671 803 sessions du jeu de test, le modèle propose **20 articles par type d'action**.

## Résultat final

| | Public Score | Private Score |
|---|---|---|
| **Version finale (v2)** | **0.56311** | **0.56209** |
| Version 1 (point de départ) | 0.50397 | 0.50359 |

> ### Score final : **0.56311** (public) / **0.56209** (private), soit **+0.06** par rapport à la version 1.

Métrique : Recall@20 pondéré, `0.10 × clics + 0.30 × carts + 0.60 × orders`.
Les soumissions ont été faites après la date limite (*late submission*) : elles n'apparaissent pas dans le classement officiel.

![Scores Kaggle](results/kaggle_scores.png)

## Pipeline

![Pipeline du projet](results/pipeline.png)

## Méthode

1. **Préparation** : conversion de `train.jsonl` et `test.jsonl` en Parquet avec `pyarrow`, sur **100 % des sessions**, en gardant les **30 derniers événements** de chaque session (141 M de lignes au total, timestamps en secondes, identifiants en `int32`).
2. **Co-visitation (GPU, cuDF)** : deux articles vus dans la même session à moins de 24 h l'un de l'autre sont voisins. On garde les 30 meilleurs voisins par article, avec des poids normalisés, en traitant les sessions par lots.
   - matrice `all` : tous les événements, avec un poids selon le type de l'événement voisin (clic 1, panier 6, commande 3) ;
   - matrice `buys` : seulement paniers et commandes.
   Les sessions du test sont incluses dans la co-visitation, ce que la compétition autorise.
3. **Prédiction** : pour chaque session, on additionne les voisins des derniers articles vus, avec un poids qui décroît avec l'ancienneté. Les articles déjà vus dans la session reçoivent un bonus, car ils sont souvent re-cliqués, ajoutés au panier ou commandés. Le top 20 est complété par les articles les plus populaires.
4. **Validation locale** : la dernière semaine du train sert de faux test (50 000 sessions coupées au hasard), avec des matrices construites sans cette semaine (sur la moitié des sessions pour gagner du temps). Le Recall@20 est calculé comme dans la compétition.
5. **Réglage** : recherche paramètre par paramètre (2 tours), séparément pour clics, carts et orders : choix de la matrice, bonus des articles déjà vus, poids des événements d'achat, décroissance de la récence, nombre d'événements utilisés.

### Résultats de la validation locale

| | clics | carts | orders | score pondéré |
|---|---|---|---|---|
| Départ (v1) | 0.2119 | 0.4258 | 0.6033 | 0.5109 |
| Après réglage (v2) | 0.4638 | 0.4653 | 0.6433 | **0.5719** |

Le score local suit bien le score Kaggle (0.5109 en local contre 0.50397 pour la v1, 0.5719 contre 0.56311 pour la v2).
Le plus gros gain porte sur les clics : proposer aussi des articles déjà vus dans la session (bonus 0.5 au lieu de 0) fait passer le Recall@20 des clics de 0.21 à 0.46.

### Paramètres retenus

| Type | Matrice | Bonus | Poids achats | Récence | Événements |
|---|---|---|---|---|---|
| clics | all | 0.5 | 1 | 1.0 | 20 |
| carts | all | 4 | 1 | 1.0 | 20 |
| orders | all | 4 | 2 | 1.0 | 30 |

Le réglage a retenu la matrice `all` pour les trois types : la matrice `buys` n'est donc pas utilisée dans la soumission finale.
Fichier complet : [`results/best_params.json`](results/best_params.json).

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| `otto_kaggle_100pct.ipynb` | Version 1 : conversion, co-visitation, prédiction, `submission.csv` |
| `otto_tuning_v2.ipynb` | Version 2 : validation locale, réglage, soumission finale (`submission_v2.csv`) |
| `results/` | Scores, paramètres retenus, schéma du pipeline |

## Reproduire

Les notebooks sont conçus pour Kaggle (GPU Tesla T4, cuDF disponible), avec le jeu de données de la compétition en entrée.
Sur ce matériel, la co-visitation de la v1 a pris environ 2 minutes et la prédiction environ 3 à 4 minutes (d'après les horodatages du notebook).
Les fichiers volumineux (`.parquet`, `.csv`) ne sont pas dans le dépôt.

## Limites

- Pas de reranking supervisé (par exemple LightGBM), qui est la principale piste d'amélioration.
- Les scores Kaggle sont des soumissions tardives, hors classement officiel.
- Le score local est calculé sur 50 000 sessions et des matrices construites sur la moitié des sessions : il sert à comparer des réglages, pas à prédire le score exact.
