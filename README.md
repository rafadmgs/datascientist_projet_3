# Projet 3 - Prédiction de la consommation énergétique des bâtiments de Seattle

## Contexte

Ce projet est réalisé dans le cadre de la formation Data Scientist d'OpenClassrooms.

La ville de Seattle souhaite atteindre la neutralité carbone d'ici 2050. L'objectif est de prédire la consommation énergétique des bâtiments non résidentiels à partir de leurs caractéristiques.

## Objectifs

- Réaliser une analyse exploratoire des données.
- Préparer les données pour la modélisation.
- Comparer plusieurs modèles supervisés.
- Optimiser le meilleur modèle et interpréter ses performances.

## Structure du projet

```text
project_3/
│
├── data/
│   ├── 2016_Building_Energy_Benchmarking.csv
│   └── processed/
│       ├── buildings_features.csv
│       ├── X_train.csv
│       ├── X_test.csv
│       ├── y_train.csv
│       └── y_test.csv
│
├── models/
│   └── best_model.pkl
│
├── notebooks/
│   ├── P3_E1_EDA_exploratoire_data_analysis.ipynb
│   ├── P3_E2_feature_engineering.ipynb
│   ├── P3_E3_preparation_modelisation.ipynb
│   ├── P3_E4_comparaison_supervisé.ipynb
│   └── P3_E5_optimisation_interpretation.ipynb
│
├── outputs/
│
├── pyproject.toml
├── poetry.lock
├── README.md
└── .gitignore

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Poetry
