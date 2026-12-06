# Résultats

## Scores Kaggle (soumissions tardives)

| Fichier | Description | Public Score | Private Score |
|---|---|---|---|
| `submission.csv` | Co-visitation sur 100 % des données, top 20 par type | 0.50397 | 0.50359 |
| `submission_v2.csv` | Validation locale + réglage des paramètres | **0.56311** | **0.56209** |

Gain de la v2 sur la v1 : **+0.06** (public et private).
Score = `0.10 × Recall@20(clics) + 0.30 × Recall@20(carts) + 0.60 × Recall@20(orders)`.

## Validation locale

| | clics | carts | orders | score pondéré |
|---|---|---|---|---|
| Départ | 0.2119 | 0.4258 | 0.6033 | 0.5109 |
| Après réglage | 0.4638 | 0.4653 | 0.6433 | 0.5719 |

Taille de la validation : 50 000 sessions (48 722 avec réponse pour les clics, 10 818 pour les carts, 5 514 pour les orders).
Seul l'écart avant/après est directement comparable : le score local diffère du score Kaggle (autre période, matrices sur la moitié des sessions).

## Paramètres retenus

Voir [`best_params.json`](best_params.json).

## Fichiers

- `pipeline.png` : schéma du pipeline
- `kaggle_scores.png` : capture de la page *Submissions* de Kaggle
