# Project Title

⚠️ Replace this title with the **name of your project**

---

# 1. Project Information

Fill in the following information.

- **Titre du projet:** [Brankruptcy Project]
- **Nom du groupe:** [Insert group name]
- **Membres du groupe:**  
  - Camille Arnaune
  - Rose Cauqil
  - Shayna Delgado
  - Penelope Ledunois
  - Amaury Mulocher
  - Louisa Panella 

- **Course Name:** AI In Finance
- **Instructor:** Nicolas De Roux & Mohamed EL FAKIR
- **Submission Date:** [06/12/2026]

---

# 2. Project Description

La prédiction de la faillite des entreprises est un enjeu important en finance. Une faillite peut avoir des conséquences significatives pour les investisseurs, les banques, les salariés et les autres parties prenantes. Cependant, il n'est pas toujours évident d'anticiper les difficultés financières d'une entreprise, car celles-ci peuvent résulter de plusieurs facteurs : un endettement trop élevé, une faible rentabilité ou encore des problèmes de liquidité.

Dans ce projet, nous utilisons des techniques de Machine Learning appliquées aux données financières historiques d'entreprises américaines afin d'identifier les signes avant-coureurs d'une faillite. Ce type de modèle pourrait notamment aider les banques, les investisseurs et les analystes financiers à mieux évaluer le risque de défaillance des entreprises.

---

# 3. Project Goal

L'objectif de ce projet est de développer un modèle de Machine Learning capable de prédire si une entreprise risque de faire faillite au cours de l'année suivante à partir de ses données financières.

Nous cherchons à comparer les performances de plusieurs modèles de classification afin d'identifier celui qui est le plus adapté à notre problématique. Nous souhaitons également comprendre quelles variables financières contribuent le plus à la prédiction d'une faillite.

Un modèle performant doit être capable d'identifier un maximum d'entreprises à risque tout en limitant le nombre de fausses alertes.

---

# 4. Task Definition

- **Task Type :** Apprentissage supervisé - classification binaire.
- **Input Variables :** Données comptables et financières des entreprises ainsi que des ratios financiers de rentabilité, de liquidité et d'endettement.
- **Target Variable :** `bankruptcy_next_year`, indiquant si une entreprise fait faillite l'année suivante selon notre hypothèse de construction de la cible.
- **Evaluation Metrics :** Accuracy, Precision, Recall, F1-score, ROC-AUC et Average Precision.

---

# 5. Dataset Description

## Dataset Overview

Notre base de données contient des informations financières annuelles sur 8 971 entreprises américaines entre 1999 et 2018. Chaque ligne correspond à une entreprise pour une année donnée. Les données proviennent principalement du bilan et du compte de résultat des entreprises.

- **Number of samples :** 78 682 observations initiales.
- **Number of features :** 18 variables financières initiales et 21 variables explicatives après preprocessing.
- **Number of companies :** 8 971 entreprises.
- **Target variable :** `bankruptcy_next_year`, construite lors du preprocessing.
- **Data source :** American Bankruptcy Dataset (`american_bankruptcy.csv`).
- **Time period :** 1999-2018.

## Feature Description

| Feature | Description | Type |
|---|---|---|
| company_name | Identifiant de l'entreprise | Catégorielle |
| year | Année de l'observation | Temporelle |
| X1 | Actifs courants (Current Assets) | Numérique |
| X2 | Coût des ventes (COGS) | Numérique |
| X3 | Dotations aux amortissements | Numérique |
| X4 | EBITDA | Numérique |
| X5 | Stocks | Numérique |
| X6 | Résultat net | Numérique |
| X7 | Créances totales | Numérique |
| X8 | Valeur de marché | Numérique |
| X9 | Ventes nettes | Numérique |
| X10 | Total des actifs | Numérique |
| X11 | Dette à long terme | Numérique |
| X12 | EBIT | Numérique |
| X13 | Marge brute en valeur | Numérique |
| X14 | Passifs courants | Numérique |
| X15 | Résultats mis en réserve | Numérique |
| X16 | Chiffre d'affaires total | Numérique |
| X17 | Total des passifs | Numérique |
| X18 | Charges opérationnelles | Numérique |
| status_label | Statut de l'entreprise | Catégorielle |

Nous avons également construit quatre ratios financiers afin de mieux mesurer la santé financière des entreprises et de faciliter la comparaison entre des entreprises de tailles différentes.

| Feature | Calcul | Objectif |
|---|---|---|
| Debt Ratio | Total Liabilities / Total Assets | Mesurer l'endettement |
| ROA | Net Income / Total Assets | Mesurer la rentabilité des actifs |
| Current Ratio | Current Assets / Current Liabilities | Mesurer la liquidité à court terme |
| EBITDA Margin | EBITDA / Total Revenue | Mesurer la rentabilité opérationnelle |

## Target Variable

La variable cible initiale, `status_label`, indique si une entreprise est considérée comme toujours en activité (`alive`) ou en faillite (`failed`).

Cependant, cette variable prend la même valeur pour toutes les années d'une même entreprise. Elle ne permet donc pas directement de prédire une faillite à un horizon d'un an.

Nous avons ainsi créé une nouvelle variable cible, `bankruptcy_next_year`, qui prend deux valeurs :

- **0 :** Aucune faillite identifiée l'année suivante.
- **1 :** Faillite supposée de l'entreprise l'année suivante.

Pour construire cette variable, nous avons supposé que la dernière année disponible d'une entreprise identifiée comme `failed` correspondait à son année de faillite. L'observation de l'année précédente prend alors la valeur 1, à condition que les deux années soient consécutives.

## Data Types

Notre base de données contient plusieurs types de variables :

- **Variables numériques :** les données financières des entreprises, telles que le chiffre d'affaires, l'EBITDA, le résultat net, les actifs et les passifs, ainsi que les ratios financiers construits.
- **Variables catégorielles :** l'identifiant de l'entreprise et son statut initial.
- **Variables temporelles :** l'année associée à chaque observation.

Il s'agit de données de panel puisque nous disposons de plusieurs observations dans le temps pour une même entreprise.

## Data Distribution

Notre base de données présente un fort déséquilibre entre les entreprises en activité et les entreprises en faillite.

La répartition initiale des entreprises est la suivante :

| Statut | Nombre d'entreprises | Pourcentage |
|---|---:|---:|
| Alive | 8 362 | 93,21 % |
| Failed | 609 | 6,79 % |
| Total | 8 971 | 100 % |

Après la construction de notre nouvelle variable cible, nous obtenons la répartition suivante :

| Variable cible | Nombre d'observations | Pourcentage |
|---|---:|---:|
| 0 - Pas de faillite l'année suivante | 68 307 | 99,14 % |
| 1 - Faillite l'année suivante | 594 | 0,86 % |
| Total | 68 901 | 100 % |

Ce déséquilibre constitue l'une des principales difficultés de notre projet. Un modèle qui prédirait systématiquement l'absence de faillite obtiendrait une accuracy supérieure à 99 %, sans pour autant être capable d'identifier les entreprises en difficulté.

Par ailleurs, certaines variables financières, comme le chiffre d'affaires et le total des actifs, présentent des distributions asymétriques en raison des différences de taille entre les entreprises. D'autres variables, comme le résultat net ou l'EBITDA, peuvent prendre des valeurs positives ou négatives.

## Data Quality

L'analyse exploratoire de notre base de données nous a permis d'identifier plusieurs éléments :

- Aucune valeur manquante dans la base de données initiale.
- Aucun doublon pour une même entreprise et une même année.
- Présence de valeurs extrêmes dans certaines variables financières.
- Présence de 810 écarts de plus d'un an entre deux observations successives d'une même entreprise.
- Redondance entre les variables Net Sales et Total Revenue.
- Fort déséquilibre entre les deux classes de la variable cible.

Ces éléments ont été pris en compte lors du preprocessing et de la construction des modèles.

---

# 6. Data Preprocessing

Avant d'entraîner nos modèles, nous avons réalisé plusieurs étapes de préparation des données.

### 1. Renommage des variables

Nous avons remplacé les noms des variables X1 à X18 par leurs véritables intitulés financiers afin de faciliter la compréhension des données et l'interprétation des résultats.

### 2. Vérification de la qualité des données

Nous avons vérifié la présence de valeurs manquantes, de doublons et d'éventuelles incohérences dans les données. Nous avons également trié les observations par entreprise et par année afin de reconstituer leur historique financier.

### 3. Construction de la variable cible

Nous avons créé la variable `bankruptcy_next_year` afin de prédire une faillite à un horizon d'un an.

Nous avons uniquement conservé les observations pour lesquelles nous disposions de données sur l'année suivante. Cette étape permet de garantir un horizon de prédiction identique pour toutes les observations retenues.

Après cette étape, notre base de données contient 68 901 observations.

### 4. Suppression des variables inutiles ou redondantes

Nous avons supprimé les variables qui ne devaient pas être utilisées pour entraîner nos modèles, notamment l'identifiant de l'entreprise, l'année, le statut initial et les variables intermédiaires utilisées pour construire la cible.

Cette étape permet notamment d'éviter le data leakage.

Nous avons également supprimé la variable Net Sales, car elle contenait les mêmes informations que Total Revenue.

### 5. Feature Engineering

Nous avons construit quatre ratios financiers :

- Debt Ratio
- Return on Assets (ROA)
- Current Ratio
- EBITDA Margin

L'utilisation de ratios financiers permet de compléter les données financières brutes et de limiter l'influence de la taille des entreprises dans leur comparaison.

Ces ratios permettent notamment de mieux appréhender la rentabilité, la liquidité et le niveau d'endettement des entreprises.

### 6. Traitement des valeurs manquantes et infinies

Lors du calcul des ratios financiers, nous avons pris en compte le risque de division par zéro et de création de valeurs infinies.

Après vérification, aucune valeur manquante n'a été identifiée dans les quatre ratios construits.

### 7. Séparation des données

Nous avons séparé notre base de données en deux ensembles :

- Training set : 80 % des entreprises.
- Test set : 20 % des entreprises.

Nous avons effectué cette séparation au niveau des entreprises et non des observations individuelles. Ainsi, une même entreprise ne peut pas être présente à la fois dans le training set et dans le test set.

Cette approche permet de limiter le risque de data leakage et d'évaluer la capacité de nos modèles à généraliser leurs prédictions à de nouvelles entreprises.

Nous avons également utilisé une stratification selon le statut initial des entreprises afin de conserver une proportion similaire d'entreprises en faillite dans les deux ensembles.

| Dataset | Nombre d'observations | Nombre de variables explicatives |
|---|---:|---:|
| Training set | 55 087 | 21 |
| Test set | 13 814 | 21 |
| Total | 68 901 | 21 |

### 8. Standardisation des variables

Nous avons utilisé `StandardScaler` pour standardiser les variables explicatives utilisées dans la régression logistique.

En effet, les variables financières présentent des ordres de grandeur très différents. La standardisation permet de les ramener à une échelle comparable.

Le scaler a été ajusté uniquement sur le training set, puis appliqué au test set afin d'éviter le data leakage.

Cette étape n'est pas nécessaire pour le Decision Tree et le Random Forest, car ces modèles ne sont pas sensibles à l'échelle des variables.

### 9. Gestion du déséquilibre des classes

Compte tenu de la faible proportion de faillites dans notre base de données, nous avons utilisé le paramètre `class_weight="balanced"` lors de l'entraînement de nos trois modèles.

Ce paramètre permet d'accorder davantage de poids à la classe minoritaire afin que les modèles ne privilégient pas systématiquement la classe majoritaire.

---

# 7. Modeling Approach

## Chosen Models

Nous avons choisi trois modèles de classification afin de comparer différentes approches de Machine Learning.

### Logistic Regression

La régression logistique permet d'estimer la probabilité qu'une entreprise fasse faillite à partir de ses caractéristiques financières.

Nous avons choisi ce modèle pour sa simplicité, son interprétabilité et son utilisation fréquente dans l'analyse du risque de crédit.

### Decision Tree

Le Decision Tree repose sur une succession de règles de décision permettant de classer les observations.

Contrairement à la régression logistique, il permet de prendre en compte des relations non linéaires et des interactions entre les différentes variables financières.

### Random Forest

Le Random Forest combine plusieurs arbres de décision afin d'obtenir des prédictions plus robustes.

L'intérêt de ce modèle est notamment de réduire le risque de surapprentissage par rapport à un arbre de décision unique et de prendre en compte des relations plus complexes entre les variables.

## Modeling Strategy

Nous avons commencé par entraîner une régression logistique, qui constitue une approche relativement simple et facilement interprétable.

Nous avons ensuite utilisé un Decision Tree, puis un Random Forest, afin d'évaluer si des modèles plus complexes permettaient d'améliorer la prédiction des faillites.

Les trois modèles ont été entraînés sur le même training set et évalués sur le même test set afin de pouvoir comparer leurs performances.

### Baseline Model

Nous avons utilisé un Dummy Classifier avec la stratégie `most_frequent` comme modèle de référence.

Ce modèle prédit systématiquement la classe majoritaire, c'est-à-dire l'absence de faillite.

Malgré une accuracy proche de 99 %, ce modèle ne détecte aucune faillite. Il permet donc de mettre en évidence les limites de l'accuracy dans le cadre de notre problématique.

### Hyperparameters

Nous avons défini manuellement certains hyperparamètres afin de contrôler la complexité des modèles et de limiter le risque d'overfitting.

| Modèle | Principaux paramètres |
|---|---|
| Logistic Regression | `max_iter=1000`, `class_weight="balanced"` |
| Decision Tree | `max_depth=5`, `class_weight="balanced"` |
| Random Forest | `n_estimators=100`, `max_depth=10`, `class_weight="balanced"` |

Nous avons également fixé le `random_state` à 42 afin de garantir la reproductibilité de nos résultats.

Nous n'avons pas réalisé de recherche systématique des hyperparamètres ni de cross-validation. Notre approche repose sur une comparaison des trois modèles à partir d'une même séparation des données au niveau des entreprises.

Enfin, nous avons étudié l'importance des variables à partir du Random Forest afin d'identifier les indicateurs financiers qui contribuent le plus aux prédictions du modèle.

## Evaluation Metrics

Compte tenu du fort déséquilibre entre les deux classes, nous avons choisi plusieurs métriques complémentaires pour évaluer les performances de nos modèles.

| Métrique | Description | Intérêt pour notre projet |
|---|---|---|
| Accuracy | Proportion de prédictions correctes | Donne une vision globale des performances, mais reste peu pertinente seule en raison du déséquilibre des classes. |
| Precision | Proportion de faillites correctement identifiées parmi les faillites prédites | Permet de mesurer la fiabilité des alertes et de limiter les faux positifs. |
| Recall | Proportion de faillites réelles correctement identifiées | Permet de mesurer la capacité du modèle à détecter les entreprises en difficulté. |
| F1-score | Moyenne harmonique de la Precision et du Recall | Permet d'évaluer le compromis entre la détection des faillites et la limitation des fausses alertes. |
| ROC-AUC | Capacité du modèle à distinguer les deux classes pour différents seuils de classification | Permet de comparer le pouvoir discriminant des modèles. |
| Average Precision | Mesure synthétique des performances de la courbe Precision-Recall | Particulièrement adaptée aux problèmes de classification avec une classe positive minoritaire. |

Nous avons également utilisé des matrices de confusion afin d'analyser les vrais positifs, les vrais négatifs, les faux positifs et les faux négatifs de chaque modèle.

Dans notre projet, nous accordons une importance particulière au Recall, car ne pas détecter une entreprise qui risque de faire faillite peut avoir des conséquences financières importantes pour un investisseur ou un créancier.

Cependant, un Recall élevé ne suffit pas si le modèle génère trop de fausses alertes. Nous analysons donc également le F1-score et l'Average Precision afin d'évaluer le compromis entre la Precision et le Recall.

Enfin, nous comparons les courbes Precision-Recall des différents modèles afin d'évaluer leurs performances pour différents seuils de classification.

---

# 8. Project Structure

Notre projet est organisé autour de trois fichiers principaux :

- `bankruptcy_project (1).ipynb` : notebook Python contenant l'ensemble de notre démarche, du chargement des données à l'évaluation des modèles, en passant par l'analyse exploratoire, le preprocessing et l'entraînement des modèles de Machine Learning.
- `american_bankruptcy.csv` : base de données initiale contenant les informations financières historiques des entreprises américaines.
- `README.md` : fichier de documentation présentant le contexte, les objectifs, la méthodologie et l'organisation du projet.


---

# 9. Installation

📌 **Instructions:**  
Explain how to install project dependencies.

Example:

```bash
pip install -r requirements.txt
