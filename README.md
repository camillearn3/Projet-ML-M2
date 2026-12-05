

# Brankruptcy Project

---

# 1. Information


- **Titre du projet:** Brankruptcy Project
- **Nom du groupe:** Magistère de finance
- **Membres du groupe:**  
  - Camille Arnaune
  - Rose Cauquil
  - Shayna Delgado
  - Penelope Ledunois
  - Amaury Mulocher
  - Louisa Panella 

- **Nom du cours:** Machine Learning
- **Professeurs:** Nicolas De Roux & Mohamed EL FAKIR
- **Date:** 06/12/2026

---

# 2. Description du projet

La prédiction de la faillite des entreprises est un enjeu important en finance. Une faillite peut avoir des conséquences significatives pour les investisseurs, les banques, les salariés et les autres parties prenantes. Cependant, il n'est pas toujours évident d'anticiper les difficultés financières d'une entreprise, car celles-ci peuvent résulter de plusieurs facteurs : un endettement trop élevé, une faible rentabilité ou encore des problèmes de liquidité.

Dans ce projet, nous utilisons des techniques de Machine Learning appliquées aux données financières historiques d'entreprises américaines afin d'identifier les signes avant-coureurs d'une faillite. Ce type de modèle pourrait notamment aider les banques, les investisseurs et les analystes financiers à mieux évaluer le risque de défaillance des entreprises.

---

# 3. Objectif du projet

L'objectif de ce projet est de développer un modèle de Machine Learning capable de prédire si une entreprise risque de faire faillite au cours de l'année suivante à partir de ses données financières.

Nous cherchons à comparer les performances de plusieurs modèles de classification afin d'identifier celui qui est le plus adapté à notre problématique. Nous souhaitons également comprendre quelles variables financières contribuent le plus à la prédiction d'une faillite.

Un modèle performant doit être capable d'identifier un maximum d'entreprises à risque tout en limitant le nombre de fausses alertes.

---

# 4. Taches

- **Task Type :** Apprentissage supervisé - classification binaire.
- **Input Variables :** Données comptables et financières des entreprises ainsi que des ratios financiers de rentabilité, de liquidité et d'endettement.
- **Target Variable :** `bankruptcy_next_year`, indiquant si une entreprise fait faillite l'année suivante selon notre hypothèse de construction de la cible.
- **Evaluation Metrics :** Accuracy, Precision, Recall, F1-score, ROC-AUC et Average Precision.

---
# 5. Description du Dataset *

## Dataset Overview

Notre base de données contient des informations financières annuelles sur 8 971 entreprises américaines entre 1999 et 2018. Chaque observation correspond à une entreprise pour une année donnée.

- **Nombre d'observations initiales :** 78 682.
- **Nombre de variables financières initiales :** 18.
- **Nombre de variables explicatives après preprocessing :** 21.
- **Nombre d'entreprises :** 8 971.
- **Variable cible :** `bankruptcy_next_year`.
- **Source :** American Bankruptcy Dataset (`american_bankruptcy.csv`).
- **Période étudiée :** 1999-2018.
  
## Feature Description

La base de données contient 18 variables financières numériques (X1 à X18), que nous pouvons regrouper en plusieurs catégories :

- **Données du bilan :** actifs courants, stocks, créances, total des actifs, dette à long terme, passifs courants, résultats mis en réserve et total des passifs.
- **Données du compte de résultat :** coût des ventes (COGS), dotations aux amortissements, EBITDA, résultat net, ventes nettes, EBIT, marge brute, chiffre d'affaires et charges opérationnelles.
- **Données de marché :** valeur de marché de l'entreprise.

La base contient également deux variables catégorielles : `company_name`, qui correspond à l'identifiant de l'entreprise, et `status_label`, qui indique son statut (`alive` ou `failed`).

Enfin, la variable temporelle `year` correspond à l'année de l'observation.

Nous avons également construit quatre ratios financiers afin de mieux évaluer la santé financière des entreprises :

- **Debt Ratio (Total Liabilities / Total Assets) :** mesure le niveau d'endettement de l'entreprise.
- **ROA (Net Income / Total Assets) :** mesure la rentabilité des actifs de l'entreprise.
- **Current Ratio (Current Assets / Current Liabilities) :** mesure la capacité de l'entreprise à faire face à ses obligations financières à court terme.
- **EBITDA Margin (EBITDA / Total Revenue) :** mesure la rentabilité opérationnelle de l'entreprise.

Ces ratios permettent de comparer des entreprises de tailles différentes et d'identifier plus facilement les signes de difficultés financières.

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

Nous avons utilisé `StandardScaler` pour standardiser les variables explicatives utilisées dans la régression logistique. En effet, les données financières présentent des ordres de grandeur très différents.

Le scaler est ajusté sur le training set, puis appliqué au test set afin d'éviter le data leakage.

Dans notre analyse avec SMOTE, nous avons également standardisé les variables avant le suréchantillonnage, y compris pour le Decision Tree et le Random Forest. Cette étape permet d'éviter que les variables financières ayant les valeurs les plus élevées dominent le calcul des distances entre les observations.

### 9. Gestion du déséquilibre des classes

Compte tenu de la faible proportion de faillites dans notre base de données (0,86 %), nous avons comparé deux méthodes permettant de traiter le déséquilibre des classes :

- **Class Weight :** cette méthode consiste à accorder davantage de poids aux observations de la classe minoritaire lors de l'entraînement des modèles.
- **SMOTE (Synthetic Minority Over-sampling Technique) :** cette méthode consiste à générer de nouvelles observations synthétiques de la classe minoritaire à partir des observations existantes et de leurs plus proches voisins.

Pour le SMOTE, nous avons retenu un `sampling_strategy=0.3` et un nombre de voisins `k_neighbors=5`. Cela signifie que le nombre d'observations de la classe minoritaire après suréchantillonnage représente 30 % du nombre d'observations de la classe majoritaire.

Le SMOTE est appliqué uniquement aux données d'entraînement afin d'éviter le data leakage et de conserver la distribution réelle des faillites dans le test set.

Nous avons utilisé des pipelines intégrant une imputation par la médiane, une standardisation lorsque nécessaire, le SMOTE et l'entraînement du modèle. Cette approche permet notamment de réappliquer le preprocessing et le suréchantillonnage à chaque fold de la cross-validation.---

# 7. Modeling Approach

## Chosen Models

Nous avons choisi trois modèles de classification afin de comparer différentes approches de Machine Learning.

### Logistic Regression

La régression logistique permet d'estimer la probabilité qu'une entreprise fasse faillite à partir de ses caractéristiques financières.

Nous avons choisi ce modèle pour sa simplicité, son interprétabilité et son utilisation fréquente dans l'analyse du risque de crédit.

Nous avons également étudié l'évolution de sa fonction de perte (Log-loss pondérée) au cours de 100 itérations afin d'analyser son comportement pendant l'entraînement.

### Decision Tree

Le Decision Tree repose sur une succession de règles de décision permettant de classer les observations.

Contrairement à la régression logistique, il permet de prendre en compte des relations non linéaires et des interactions entre les différentes variables financières.

### Random Forest

Le Random Forest combine plusieurs arbres de décision afin d'obtenir des prédictions plus robustes.

L'intérêt de ce modèle est notamment de réduire le risque de surapprentissage par rapport à un arbre de décision unique et de prendre en compte des relations plus complexes entre les variables.

## Modeling Strategy

Dans un premier temps, nous avons entraîné nos trois modèles en utilisant le paramètre `class_weight="balanced"` afin de tenir compte du déséquilibre des classes.

Nous avons ensuite étudié l'impact du SMOTE sur les performances des modèles et comparé différentes stratégies de gestion du déséquilibre.

Enfin, nous avons réalisé une analyse des seuils de décision afin de déterminer si un seuil différent de 0,5 permettait d'améliorer la détection des faillites.

### Baseline Model

Nous avons utilisé un Dummy Classifier avec la stratégie `most_frequent` comme modèle de référence.

Ce modèle prédit systématiquement la classe majoritaire, c'est-à-dire l'absence de faillite.

Malgré une accuracy supérieure à 99 %, ce modèle ne détecte aucune faillite. Il permet donc de mettre en évidence les limites de l'accuracy dans le cadre de notre problématique.

Dans notre analyse avec SMOTE, nous avons également utilisé une régression logistique sans traitement du déséquilibre comme modèle de référence supplémentaire.

### Hyperparameters

Nous avons défini manuellement certains hyperparamètres afin de contrôler la complexité des modèles et de limiter le risque d'overfitting.

Pour notre première analyse, nous avons retenu les paramètres suivants :

- **Logistic Regression :** `max_iter=1000`, `class_weight="balanced"`.
- **Decision Tree :** `max_depth=5`, `class_weight="balanced"`.
- **Random Forest :** `n_estimators=100`, `max_depth=10`, `class_weight="balanced"`.

Nous avons également fixé le `random_state` à 42 afin de garantir la reproductibilité de nos résultats.

Nous n'avons pas réalisé de recherche systématique des hyperparamètres. En revanche, nous avons utilisé la cross-validation pour sélectionner les seuils de décision.

### Comparaison des modèles avec et sans SMOTE

Afin d'évaluer l'intérêt du SMOTE dans notre problématique, nous avons entraîné et comparé six configurations supplémentaires :

- **LogReg_Baseline :** régression logistique sans traitement du déséquilibre des classes.
- **LogReg_Balanced :** régression logistique avec pondération des classes (`class_weight="balanced"`).
- **LogReg_SMOTE :** régression logistique entraînée sur des données rééquilibrées par SMOTE.
- **RF_Balanced :** Random Forest composé de 200 arbres avec une pondération des classes (`class_weight="balanced_subsample"`).
- **RF_SMOTE :** Random Forest composé de 200 arbres et entraîné sur des données rééquilibrées par SMOTE.
- **Tree_SMOTE :** Decision Tree avec une profondeur maximale de 8, entraîné sur des données rééquilibrées par SMOTE.

L'objectif est de déterminer si le suréchantillonnage de la classe minoritaire permet d'améliorer la détection des faillites par rapport à une simple pondération des classes.

Toutes les configurations sont évaluées sur le même test set, qui conserve la distribution initiale des classes.

Les différences de performances peuvent également être liées aux hyperparamètres des modèles, notamment à la profondeur des arbres.

### Optimisation des seuils de décision

Par défaut, les modèles de classification utilisent généralement un seuil de décision de 0,5. Cependant, ce seuil n'est pas nécessairement adapté à notre problématique, compte tenu de la très faible proportion de faillites.

Nous avons donc testé différents seuils compris entre 0,01 et 0,99, avec un pas de 0,01, afin de sélectionner pour chaque modèle celui qui maximise le F1-score.

Pour déterminer ces seuils, nous avons utilisé une cross-validation à 5 folds avec la méthode `GroupKFold`. Les observations sont regroupées par entreprise afin qu'une même entreprise ne soit pas présente simultanément dans les ensembles d'entraînement et de validation.

Les probabilités out-of-fold obtenues sur le training set nous permettent de sélectionner le seuil de décision sans utiliser le test set pour cette sélection.

Dans les pipelines utilisant le SMOTE, le suréchantillonnage est effectué uniquement sur les données d'entraînement de chaque fold.

Une fois les seuils sélectionnés, nous avons évalué les modèles sur le test set et comparé leurs performances avec celles obtenues au seuil initial de 0,5.

Cette analyse permet de mieux comprendre le compromis entre la détection des faillites et le nombre de fausses alertes.

### Feature Importance

Nous avons également étudié l'importance des variables à partir du Random Forest initial afin d'identifier les indicateurs financiers qui contribuent le plus aux prédictions du modèle.

Nous avons représenté graphiquement les dix variables les plus importantes afin de faciliter l'interprétation financière des résultats.

## Evaluation Metrics

Compte tenu du fort déséquilibre entre les deux classes, nous avons choisi plusieurs métriques complémentaires pour évaluer les performances de nos modèles.

- **Accuracy :** proportion de prédictions correctes. Cette métrique donne une vision globale des performances, mais reste peu pertinente seule en raison du déséquilibre des classes.
- **Precision :** proportion de faillites correctement identifiées parmi les faillites prédites. Elle permet de mesurer la fiabilité des alertes et de limiter les faux positifs.
- **Recall :** proportion de faillites réelles correctement identifiées. Cette métrique est particulièrement importante dans notre projet, car elle mesure la capacité du modèle à détecter les entreprises en difficulté.
- **F1-score :** moyenne harmonique de la Precision et du Recall. Elle permet d'évaluer le compromis entre la détection des faillites et la limitation des fausses alertes.
- **ROC-AUC :** mesure la capacité du modèle à distinguer les deux classes indépendamment du seuil de décision.
- **Average Precision (PR-AUC dans notre notebook) :** mesure synthétique des performances de la courbe Precision-Recall, particulièrement adaptée aux problèmes de classification déséquilibrée.

Nous avons également utilisé plusieurs représentations graphiques pour comparer les performances des modèles :

- Les matrices de confusion.
- Les courbes Precision-Recall.
- Les graphiques comparatifs des différentes métriques.
- Les graphiques représentant l'évolution de la Precision, du Recall et du F1-score en fonction du seuil de décision.

Dans notre projet, nous accordons une importance particulière au Recall, au F1-score et à l'Average Precision.

L'objectif est de détecter un maximum de faillites tout en limitant le nombre de fausses alertes. Le F1-score est notamment utilisé pour sélectionner les seuils de décision, tandis que l'Average Precision permet de comparer la capacité des modèles à identifier la classe minoritaire indépendamment d'un seuil de classification fixé.

---

---

# 8. Project Structure

Notre projet est organisé de la manière suivante :

- `data/` : dossier contenant la base de données `american_bankruptcy.csv`.
- `notebooks/` : dossier contenant le notebook `final_bankruptcy_project.ipynb`, qui présente l'ensemble de notre analyse, du preprocessing à l'évaluation des modèles.
- `Diaporama/` : dossier contenant la présentation de notre projet et la synthèse de nos résultats.
- `README.md` : fichier présentant le contexte, les objectifs et la méthodologie du projet.
- `requirements.txt` : fichier recensant les bibliothèques nécessaires à l'exécution du code.

---

---

# 9. Installation

Notre projet a été réalisé en Python à l'aide d'un notebook Jupyter.

Les principales bibliothèques que nous avons utilisées :

- `pandas` : manipulation et analyse des données.
- `numpy` : calculs numériques.
- `matplotlib` et `seaborn` : visualisation des données et des résultats.
- `scikit-learn` : preprocessing, entraînement et évaluation des modèles.
- `imbalanced-learn` : traitement du déséquilibre des classes avec SMOTE.
- `jinja2` : mise en forme des tableaux de résultats.
