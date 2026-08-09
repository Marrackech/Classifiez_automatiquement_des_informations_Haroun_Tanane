# HR Analytics — Analyse des causes d'attrition

## 📌 Présentation

Ce projet consiste à analyser les **causes potentielles de démission des employés** au sein de TechNova Partners, une entreprise spécialisée dans le conseil en transformation digitale et la vente d'applications SaaS.

Face à un taux de turnover plus élevé que d'habitude, l'objectif est d'utiliser les données RH disponibles afin d'identifier les facteurs associés aux départs des employés et de fournir aux équipes RH des informations permettant de mettre en place des actions correctives.

L'analyse combine plusieurs sources de données afin d'obtenir une vision plus complète des employés et de leurs caractéristiques.

---

## 🎯 Objectifs

Les objectifs du projet sont :

* Explorer les différentes sources de données RH.
* Identifier les différences entre les employés ayant quitté l'entreprise et ceux qui sont toujours présents.
* Fusionner et nettoyer les données provenant de plusieurs systèmes.
* Préparer les données pour la modélisation.
* Construire un modèle de classification permettant d'estimer la probabilité de démission.
* Prendre en compte le déséquilibre entre les classes.
* Comparer plusieurs approches de modélisation.
* Optimiser le modèle retenu.
* Identifier les principaux facteurs associés à l'attrition.
* Interpréter les prédictions à l'aide de **SHAP**.
* Traduire les résultats techniques en recommandations compréhensibles pour les RH.

---

## 📊 Sources de données

Le projet repose sur trois sources de données RH :

### 1. Données SIRH

Le premier fichier contient des informations relatives aux employés, notamment :

* fonction ;
* âge ;
* salaire ;
* ancienneté ;
* informations sociodémographiques.

### 2. Évaluations de performance

Le deuxième fichier contient notamment :

* les notes des évaluations annuelles ;
* les niveaux de satisfaction des employés.

### 3. Sondage employés

Le troisième fichier correspond à un sondage destiné à recueillir des informations liées au bien-être des employés.

Il contient également une variable indiquant si l'employé a quitté l'entreprise ou non, qui constitue la variable cible utilisée pour la classification.

---

## 🔄 Préparation et fusion des données

Les différentes sources doivent être explorées puis rapprochées afin de construire un dataset central exploitable pour la modélisation.

Cette étape comprend notamment :

* chargement des différents fichiers ;
* analyse de leur structure ;
* identification des variables pertinentes ;
* nettoyage des données ;
* rapprochement des différentes sources ;
* choix de la jointure appropriée ;
* création du DataFrame des features `X` ;
* création de la variable cible `y`.

Une attention particulière est portée au choix de la méthode d'encodage des variables qualitatives et à la gestion des corrélations entre les différentes features.

---

## 🔎 Analyse exploratoire

Une analyse exploratoire est réalisée afin d'identifier les différences entre les employés ayant quitté l'entreprise et ceux qui sont toujours présents.

Cette phase permet notamment de rechercher :

* les caractéristiques démographiques associées aux départs ;
* les relations entre salaire et attrition ;
* l'influence de l'ancienneté ;
* les liens avec les évaluations de performance ;
* les niveaux de satisfaction ;
* les éventuelles différences entre fonctions ou catégories d'employés.

L'objectif est de transformer ces analyses en **insights exploitables pour les équipes RH**.

---

## 🛠️ Feature Engineering

Les données sont transformées afin de créer un ensemble de variables directement exploitable par les algorithmes de machine learning.

Cette étape comprend notamment :

* sélection des features ;
* encodage des variables qualitatives ;
* analyse des corrélations ;
* création de nouvelles variables pertinentes ;
* préparation du dataset final pour `scikit-learn`.

Des fonctions Python sont utilisées autant que possible afin de rendre les transformations reproductibles et de mieux structurer le pipeline de préparation des données.

---

## 🤖 Modélisation

Le problème est formulé comme un problème de **classification binaire** :

```text
Employé
   │
   ├── Reste dans l'entreprise
   │
   └── Quitte l'entreprise
```

Plusieurs modèles sont comparés progressivement :

1. **Dummy Classifier** — modèle de référence ;
2. **Modèle linéaire** ;
3. **Modèle non linéaire**, notamment basé sur les arbres.

Cette approche permet de mesurer la difficulté du problème et de comparer les performances des modèles par rapport à une baseline.

---

## 📏 Évaluation

Les modèles sont évalués à l'aide de plusieurs indicateurs de classification :

* **Matrice de confusion**
* **Précision**
* **Rappel**
* **Classification Report**

Les performances sont étudiées à la fois sur les données d'apprentissage et de test afin de détecter un éventuel **overfitting**.

L'analyse tient également compte du contexte métier : selon les objectifs RH, le coût d'un faux positif et celui d'un faux négatif peuvent être différents.

---

## ⚖️ Gestion du déséquilibre des classes

L'attrition étant potentiellement minoritaire dans le dataset, le projet prend en compte le **déséquilibre des classes**.

Plusieurs stratégies peuvent être envisagées :

* stratification lors de la séparation des données ;
* pondération des classes avec `class_weights` ;
* undersampling ;
* oversampling ;
* utilisation de `imblearn` si nécessaire.

La **courbe Precision-Recall** est également utilisée afin d'aider à déterminer un seuil de classification adapté au contexte métier.

---

## 🔧 Optimisation du modèle

Une fois l'approche de modélisation stabilisée, le modèle non linéaire est optimisé grâce à un processus de **fine-tuning des hyperparamètres**.

L'objectif est d'améliorer les performances tout en conservant une méthodologie d'évaluation robuste.

La validation croisée permet notamment de comparer les performances sur plusieurs folds et d'étudier la moyenne ainsi que la variabilité des métriques.

---

## 🔍 Interprétation avec SHAP

Une étape importante du projet consiste à comprendre **pourquoi le modèle prédit qu'un employé présente un risque de démission**.

Le package **SHAP (SHapley Additive exPlanations)** est utilisé pour analyser l'importance des features.

Deux niveaux d'interprétation sont étudiés :

### Importance globale

Elle permet d'identifier les facteurs qui influencent le plus généralement les prédictions du modèle.

Une comparaison peut notamment être réalisée entre :

* Permutation Importance de `scikit-learn` ;
* Beeswarm Plot de SHAP ;
* importance native du modèle si celui-ci est basé sur des arbres.

### Importance locale

L'analyse locale permet d'expliquer la prédiction d'un employé particulier.

Le **Waterfall Plot** permet notamment de visualiser les variables ayant contribué positivement ou négativement à une prédiction donnée.

---

## 📈 Résultats attendus

Le projet doit permettre de produire :

* un dataset préparé pour la modélisation ;
* plusieurs modèles de classification ;
* une comparaison de leurs performances ;
* un modèle non linéaire optimisé ;
* une analyse du déséquilibre des classes ;
* des visualisations de performance ;
* une analyse globale des facteurs d'attrition ;
* des explications locales de certaines prédictions.

Ces résultats doivent ensuite être synthétisés dans une présentation destinée au management Data et aux équipes RH.

---

## 💼 Valeur métier

L'objectif n'est pas uniquement de construire un modèle performant.

Les résultats doivent permettre aux équipes RH de mieux comprendre les **facteurs associés à l'attrition** et d'identifier des leviers potentiels d'action.

L'utilisation de SHAP permet notamment de transformer les prédictions du modèle en explications compréhensibles par une audience non technique.

---

## 🛠️ Technologies utilisées

* **Python** — développement et analyse
* **Pandas** — manipulation et fusion des données
* **NumPy** — calcul numérique
* **Scikit-learn** — machine learning et évaluation
* **SHAP** — interprétabilité des modèles
* **Imbalanced-learn** — gestion potentielle du déséquilibre des classes
* **Jupyter Notebook** — exploration et modélisation
* **Matplotlib / Seaborn** — visualisation des données
* **Machine Learning** — prédiction de l'attrition
* **Classification** — prédiction du départ des employés
* **HR Analytics** — analyse des données RH

---

## 📁 Structure du projet

```text
hr-analytics-attrition/
│
├── data/
│   ├── extrait_sirh.csv
│   ├── extrait_eval.csv
│   └── extrait_sondage.csv
│
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_preparation.ipynb
│   ├── 03_modelisation.ipynb
│   ├── 04_optimisation.ipynb
│   └── 05_interpretation_shap.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── modeling.py
│   └── evaluation.py
│
├── presentation/
│   └── presentation_hr_analytics.pptx
│
├── pyproject.toml
├── README.md
└── .gitignore
```

Le projet prévoit notamment un `pyproject.toml` contenant les versions de Python compatibles ainsi que les dépendances nécessaires à l'exécution des notebooks et scripts.

---

## 🚀 Installation

Cloner le repository :

```bash
git clone <URL_DU_REPOSITORY>
cd <NOM_DU_PROJET>
```

Créer un environnement virtuel :

```bash
python -m venv venv
```

Activer l'environnement :

### macOS / Linux

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

Installer les dépendances :

```bash
pip install -e .
```

Lancer Jupyter :

```bash
jupyter notebook
```

---

## 🔮 Perspectives

Ce projet constitue une première étape vers la mise en place d'un système d'**HR Analytics** permettant d'anticiper les risques d'attrition.

Des évolutions possibles pourraient inclure :

* la mise en production du modèle sous forme d'API ;
* la création d'un dashboard RH ;
* le suivi des prédictions dans le temps ;
* l'intégration de nouvelles sources de données ;
* la mise en place d'un pipeline automatisé de réentraînement ;
* le monitoring des performances du modèle ;
* l'intégration de mécanismes de contrôle des biais et d'équité dans les décisions RH.

---

## 👨‍💻 Compétences développées

**HR Analytics · Data Cleaning · Exploratory Data Analysis · Feature Engineering · Data Preprocessing · Classification · Imbalanced Learning · Cross-Validation · Model Evaluation · Hyperparameter Optimization · SHAP · Model Explainability · Data Visualization · Machine Learning · Data Storytelling**
