# 💳 Analyse et Prédiction du Défaut de Paiement Client

## 🎯 Objectif du Projet

Ce projet vise à analyser les données de clients d'une institution financière pour construire un modèle de **Machine Learning** capable de prédire la probabilité qu'un client fasse **défaut sur son paiement** le mois suivant.

L'objectif principal n'est pas seulement de créer un modèle précis, mais aussi de **comprendre les facteurs de risque** qui conduisent à un défaut, afin de permettre des actions proactives et une meilleure gestion du risque de crédit.

---

## 📂 Le Jeu de Données

Les données utilisées [Mentionnez ici la source, par exemple : "proviennent du jeu de données 'Default of Credit Card Clients' de l'UCI Machine Learning Repository"].

Elles contiennent les informations suivantes pour chaque client :
* **Informations démographiques** (ex: âge, sexe, éducation)
* **Limite de crédit** (ex: `LIMIT_BAL`)
* **Historique des statuts de paiement** (ex: `PAY_1`, `PAY_2`, `PAY_3`...)
* **Montants des factures** (ex: `BILL_AMT1`, `BILL_AMT2`...)
* **Montants des paiements effectués** (ex: `PAY_AMT1`, `PAY_AMT2`...)
* **Variable cible** : `default.payment.next.month` (1 = Oui, 0 = Non)

---

##  méthodologie

Ce notebook suit une démarche structurée en plusieurs étapes :

1.  **Analyse Exploratoire des Données (EDA)** :
    * Nettoyage des données (gestion des valeurs manquantes, types de données).
    * Visualisation des distributions des variables.
    * Analyse des corrélations entre les caractéristiques.

2.  **Ingénierie des Caractéristiques (Feature Engineering)** :
    * Création de nouvelles variables pertinentes (ex: `total_bill_credit`, `max_retard`, `AVG_delai`) pour améliorer la performance du modèle.

3.  **Modélisation** :
    * Division des données en ensembles d'entraînement et de test.
    * Entraînement de plusieurs modèles de classification (ex: Régression Logistique, Random Forest, XGBoost).
    * Optimisation des hyperparamètres du modèle le plus performant.

4.  **Évaluation du Modèle** :
    * Analyse des performances via des métriques appropriées pour un problème déséquilibré (ex: Matrice de confusion, Précision, Rappel, F1-Score, et courbe ROC/AUC).

5.  **Interprétabilité du Modèle (XAI)** :
    * Utilisation de la bibliothèque **SHAP** pour comprendre les décisions du modèle.
    * Identification des caractéristiques qui ont le plus d'impact sur la prédiction d'un défaut de paiement.

---

## 📊 Principaux Résultats et Interprétations

L'analyse d'interprétabilité (via SHAP) a révélé les facteurs les plus influents sur le risque de défaut :

* **`PAY_1` (Statut de paiement le plus récent)** : C'est de loin le prédicteur le plus important. Un retard de paiement récent augmente massivement la probabilité de défaut.
* **Historique des retards (`max_retard`, `AVG_delai`)** : Les clients ayant un historique de retards multiples sont identifiés comme à haut risque.
* **`LIMIT_BAL` (Limite de crédit)** : Fait intéressant, une **limite de crédit élevée** est associée à un **risque plus faible**. Le modèle a appris que les clients à qui la banque fait déjà confiance (en leur accordant une limite élevée) sont moins susceptibles de faire défaut.
* **Montants des paiements (`PAY_AMT1`, `PAY_AMT2`)** : Le fait de ne payer que le minimum (ou de ne rien payer) est un indicateur de risque fort.

---

## 🛠️ Technologies et Bibliothèques

* **Python 3.x**
* **Pandas** : Manipulation et analyse des données.
* **NumPy** : Calculs numériques.
* **Matplotlib** & **Seaborn** : Visualisation des données.
* **Scikit-learn** : Prétraitement, modélisation et évaluation.
* **XGBoost / LightGBM** : Modèles (Gradient Boosting) performants.
* **SHAP** : Interprétabilité des modèles.
* **Jupyter Notebook** : Environnement de développement.

---

## 🚀 Comment l'utiliser

1.  **Clonez ce dépôt (si applicable) :**
    ```bash
    git clone [URL_de_votre_depot]
    cd [Nom_du_dossier]
    ```

2.  **Installez les dépendances :**
    (Il est recommandé de créer un environnement virtuel)
    ```bash
    pip install -r requirements.txt
    ```

3.  **Lancez Jupyter Notebook :**
    ```bash
    jupyter notebook [Nom_du_notebook.ipynb]
    ```