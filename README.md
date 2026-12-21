# Data Mining for Academic Success

**Prédire la réussite des élèves et découvrir des profils d'apprenants**

Mini-projet du module **Data Mining** — thématique : *Éducation, développement professionnel et réussite académique*.

| | |
|---|---|
| **Binôme** | Marouane KRIR et Hamza EL BAHJAOUI |
| **Classe** | 5DDSI2 |
| **Établissement** | EMSI Rabat |
| **Année universitaire** | 2026 – 2027 |

## Objectif

Utiliser la démarche de fouille de données (KDD) pour répondre à deux questions sur la réussite scolaire :

1. **Prédiction (supervisé)** : un élève va-t-il réussir (note finale `G3 ≥ 10`) ou échouer ? Peut-on le savoir **sans** connaître ses notes précédentes (`G1`, `G2`), afin de détecter tôt les élèves à risque ?
2. **Profils (non supervisé)** : quels groupes d'élèves se dégagent selon leur milieu familial, leurs habitudes et leurs résultats ?

## Données

Jeu de données **UCI – Student Performance** (Cortez & Silva, 2008), fichier de mathématiques : 395 élèves, 33 variables (démographie, famille, habitudes d'étude, loisirs, absences, notes `G1`, `G2`, `G3`). Aucune valeur manquante ; environ 67 % de réussite et 33 % d'échec.

Source : https://archive.ics.uci.edu/dataset/320/student+performance

Le notebook télécharge automatiquement les données dans `data/raw/` si elles sont absentes.

## Contenu du notebook

`Mini_projet_DataMining_Marouane_Hamza.ipynb`, entièrement commenté et exécuté :

1. Problématique et objectifs
2. Collecte des données et dictionnaire des variables
3. Analyse exploratoire (EDA)
4. Interprétation des prétraitements nécessaires
5. Comparaison de prétraitements : normalisation (aucune, min-max, z-score), valeurs aberrantes (écrêtage IQR), valeurs manquantes (suppression, moyenne, médiane, K-NN, sur des valeurs manquantes simulées)
6. Classification : baseline, régression logistique, arbre de décision, Random Forest, K-NN, avec deux scénarios (A : avec `G1` et `G2` ; B : sans)
7. Itération : choix de `k` pour K-NN et GridSearch du Random Forest
8. Bonus : régression pour prédire la note exacte
9. Clustering : K-means, méthode du coude, silhouette, ACP, CAH
10. Conclusion, limites et connaissances extraites
11. Glossaire

## Outils utilisés

- **Python 3**
- **pandas**, **numpy** : manipulation des données
- **scikit-learn** : pipelines, prétraitements, modèles, validation croisée stratifiée, GridSearchCV, métriques, K-means, CAH, ACP
- **matplotlib**, **seaborn** : visualisations
- **Jupyter** (nbformat, nbclient, ipykernel) : notebook

## Lancer le projet

```bash
pip install -r requirements.txt
jupyter notebook Mini_projet_DataMining_Marouane_Hamza.ipynb
```

Les graines aléatoires sont fixées (`random_state=42`) pour que les résultats soient reproductibles.
