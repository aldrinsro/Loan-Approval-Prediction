
**Loan Approval Prediction using Pytho**n
# Documentation du Projet : Prédiction d'Approbation de Prêt

Ce projet vise à automatiser le processus d'éligibilité aux prêts en utilisant des techniques d'apprentissage automatique.

## 1. Description des Données
Le dataset contient des informations sur les demandeurs (Sexe, État civil, Revenus, etc.) et le statut final du prêt.

## 2. Étapes de Prétraitement
- **Nettoyage** : Suppression de la colonne `Loan_ID` non pertinente.
- **Gestion des valeurs manquantes** :

Documentation du Projet : Prédiction d'Approbation de Prêt
Ce projet vise à automatiser le processus d'éligibilité aux prêts en utilisant des techniques d'apprentissage automatique.

1. Description des Données
Le dataset contient des informations sur les demandeurs (Sexe, État civil, Revenus, etc.) et le statut final du prêt.

2. Étapes de Prétraitement
Nettoyage : Suppression de la colonne Loan_ID non pertinente.
Gestion des valeurs manquantes :
Variables catégorielles (Gender, Married, etc.) : Imputation par le mode.
Variables numériques (LoanAmount) : Imputation par la médiane.
Traitement des Outliers : Utilisation de la méthode de l'Écart Interquartile (IQR) sur ApplicantIncome et CoapplicantIncome pour stabiliser le modèle.
Encodage : Transformation des variables catégorielles en variables numériques via le One-Hot Encoding.
Mise à l'échelle : Utilisation de StandardScaler pour normaliser les données numériques.
3. Analyse Exploratoire (EDA)
Visualisations interactives avec Plotly :

Répartition du statut des prêts (Pie Chart).
Distributions démographiques (Bar Charts).
Analyse des corrélations avec le statut du prêt (Box plots et Histogrammes).
4. Modélisation
Modèle : Support Vector Classifier (SVC).
Entraînement : Découpement en 80% entraînement et 20% test.
Résultats : Prédictions générées sur l'ensemble de test et intégrées dans un DataFrame final pour comparaison.
