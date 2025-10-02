# HR-Attrition-Analysis
Analyse prédictive de l’attrition RH avec Machine Learning (Logistic Regression, Random Forest, XGBoost, SMOTE)
# Description du projet

Ce projet a pour objectif de prédire le risque d’attrition des employés d’une entreprise à partir de leurs données RH.
L’analyse et la prédiction permettent aux équipes RH de mieux comprendre les facteurs de départ et de prendre des décisions pour améliorer la rétention.

# Technologies et outils utilisés

Langage : Python 3

Data Science & ML : pandas, numpy, scikit-learn, imbalanced-learn (SMOTE), xgboost

Visualisation / EDA : matplotlib, seaborn

Sauvegarde des modèles : joblib

# Dataset

Le dataset contient des informations RH d’employés, incluant :

Données personnelles : Age, Gender, DistanceFromHome

Données professionnelles : JobLevel, JobRole, Department, BusinessTravel

Performance et satisfaction : JobSatisfaction, EnvironmentSatisfaction, WorkLifeBalance, PerformanceRating

Informations sur le salaire et les avantages : MonthlyIncome, StockOptionLevel, PercentSalaryHike

Historique de carrière : YearsAtCompany, YearsInCurrentRole, YearsSinceLastPromotion, YearsWithCurrManager

Target : Attrition (0 = Pas de départ, 1 = Départ)

# Prétraitement des données

Vérification des valeurs manquantes et traitement (imputation de la médiane).

Détection et suppression des doublons.

Encodage des variables catégorielles (OverTime, Gender, etc.)

Normalisation des features numériques avec StandardScaler.

Gestion du déséquilibre des classes avec : class_weight='balanced' pour certains modèles, SMOTE pour générer des échantillons synthétiques de la classe minoritaire.

# Utilisation

1-Cloner le projet :

git clone <ton-repo-github>


2-Installer les dépendances :

pip install -r requirements.txt


