<div align="center">

# 🎓 Data Mining for Academic Success

### Prédire la réussite des élèves et découvrir des profils d'apprenants

*Mini-projet Data Mining · Éducation, développement professionnel et réussite académique*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![EMSI](https://img.shields.io/badge/EMSI-Rabat-0A66C2)

</div>

---

## 👥 Équipe

| | |
|---|---|
| **Binôme** | Marouane KRIR · Hamza EL BAHJAOUI |
| **Classe** | 5DDSI2 |
| **Établissement** | EMSI Rabat |
| **Année universitaire** | 2026 – 2027 |
| **Module** | Data Mining |

## 🎯 Contexte et but du projet

Chaque année, une part importante d'élèves échoue sans que l'on s'en aperçoive à temps. Quand la note du dernier trimestre arrive, il est déjà trop tard pour agir.

Ce projet applique la démarche de fouille de données (**KDD**) à des données scolaires pour répondre à deux questions :

1. **🔮 Prédire** : un élève va-t-il **réussir ou échouer** (note finale `G3 ≥ 10`) ? Et surtout, peut-on le savoir **sans connaître ses notes précédentes** (`G1`, `G2`), à partir de son profil et de ses habitudes, pour repérer tôt les élèves à risque ?
2. **🧩 Comprendre** : quels **profils d'apprenants** se dégagent naturellement (milieu familial, sorties, alcool, absences, résultats) ?

Le but n'est pas seulement d'obtenir un score : c'est d'**interpréter** les résultats, de comparer plusieurs choix de prétraitement et de modèles, et de tirer des enseignements utiles à un établissement.

## 📊 Données

**UCI – Student Performance** (Cortez & Silva, 2008), fichier de mathématiques.

- 395 élèves, 33 variables : démographie, famille, habitudes d'étude, loisirs, santé, absences, notes `G1`, `G2`, `G3`
- Aucune valeur manquante, aucun doublon
- Classes déséquilibrées : environ **67 % de réussite** et **33 % d'échec**

🔗 Source : https://archive.ics.uci.edu/dataset/320/student+performance

> Le notebook télécharge les données tout seul dans `data/raw/` si elles sont absentes.

## 🧭 Démarche suivie

```
Données → Observation → Prétraitements → Modèles → Évaluation → Itération → Conclusion
```

| # | Étape | Contenu |
|---|-------|---------|
| 1 | Problématique | Objectifs et variable cible |
| 2 | Données | Collecte et dictionnaire des variables |
| 3 | Exploration (EDA) | Distributions, corrélations, valeurs aberrantes |
| 4 | Interprétation | Prétraitements cohérents pour chaque variable |
| 5 | Prétraitements comparés | Normalisation (aucune, min-max, z-score), écrêtage IQR des absences, valeurs manquantes (suppression, moyenne, médiane, K-NN) |
| 6 | Classification | Baseline, régression logistique, arbre de décision, Random Forest, K-NN |
| 7 | Itération | Choix de `k` pour K-NN, GridSearch du Random Forest |
| 8 | Bonus régression | Prédire la note exacte |
| 9 | Clustering | K-means, méthode du coude, silhouette, ACP, CAH |
| 10 | Conclusion | Résultats, limites, connaissances extraites |
| 11 | Glossaire | Définitions des notions utilisées |

## 💡 Points forts de l'approche

- **Deux scénarios** pour éviter une fausse bonne performance : **A** avec `G1` et `G2` (très prédictifs), **B** sans (plus difficile, mais utile pour la prévention).
- **Pas de fuite de données** : tous les prétraitements sont dans des `Pipeline` scikit-learn et évalués par **validation croisée stratifiée à 5 plis**.
- **Métriques adaptées au déséquilibre** : F1 macro et rappel de la classe « échec », en plus de l'accuracy, comparées à une baseline.
- **Plusieurs techniques comparées**, dont certaines hors cours (régression logistique, Random Forest, GridSearch).
- **Honnêteté sur les limites** : petit échantillon, valeurs manquantes simulées, corrélation ≠ causalité, enjeux éthiques.

## 🔎 Résultats principaux

- Sans `G1` et `G2`, les modèles ne battent pas la baseline en accuracy, mais détectent une part des échecs que la baseline ne voit jamais (0 %). La régression logistique obtient le meilleur F1 macro en validation croisée (≈ 0,60).
- Après réglage, le Random Forest équilibré fait passer le rappel de la classe « échec » de 23 % à 46 % sur le jeu de test.
- En régression, avec `G1` et `G2` le Random Forest atteint un R² d'environ 0,80 (erreur moyenne ≈ 1,2 point) ; sans eux, le R² tombe à environ 0,32.
- Le clustering K-means (k = 3) fait ressortir trois profils : **milieu favorisé sans échec**, **parcours fragile** et **sorties, alcool et absences**.

Le détail et les nuances sont dans la conclusion du notebook.

## 🛠️ Outils utilisés

| Domaine | Outils |
|---------|--------|
| Langage | Python 3 |
| Données | pandas, numpy |
| Machine learning | scikit-learn (Pipeline, ColumnTransformer, validation croisée, GridSearchCV, K-means, CAH, ACP) |
| Visualisation | matplotlib, seaborn |
| Notebook | Jupyter (nbformat, nbclient, ipykernel) |

## 🚀 Lancer le projet

```bash
git clone https://github.com/Marouane-K/Data-Mining-for-Academic-Success-DDSI.git
cd Data-Mining-for-Academic-Success-DDSI
pip install -r requirements.txt
jupyter notebook Mini_projet_DataMining_Marouane_Hamza.ipynb
```

Les graines aléatoires sont fixées (`random_state=42`) : les résultats sont reproductibles.

## 📁 Structure

```
├── Mini_projet_DataMining_Marouane_Hamza.ipynb   # notebook complet, commenté et exécuté
├── requirements.txt                              # dépendances Python
├── README.md
└── data/raw/                                     # données UCI (téléchargées automatiquement)
```

## 📚 Référence

P. Cortez et A. Silva, *Using Data Mining to Predict Secondary School Student Performance*, 2008.
