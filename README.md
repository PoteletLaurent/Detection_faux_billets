# Détection de Faux Billets - Analyse de Données & Machine Learning

![Python](https://img.shields.io/badge/Python-3.13-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-red.svg)

## Présentation du Projet
Ce projet vise à concevoir un algorithme capable d'identifier automatiquement les **contrefaçons** de billets de banque à partir de leurs caractéristiques géométriques (longueur, diagonale, marges, etc.). 

L'enjeu est double :
1.  **Fiabilité technique** : Créer un modèle avec un taux d'erreur proche de zéro.
2.  **Rigueur statistique** : Justifier chaque étape du traitement, notamment la gestion des données manquantes.

---

## Méthodologie

### 1. Analyse Exploratoire & Nettoyage
* **Identification des Outliers** : Utilisation de Boxplots pour détecter les valeurs aberrantes influençant les modèles.
* **Traitement des données manquantes** : La variable `margin_low` présentait des valeurs manquantes. Plutôt qu'une simple imputation par la moyenne, une **Régression Linéaire Multiple** a été utilisée pour prédire ces valeurs en fonction des autres dimensions du billet ($R^2 = 0.546$), préservant ainsi la cohérence géométrique des données.

### 2. Modélisation (Supervisée vs Non-Supervisée)
Deux approches ont été comparées pour valider la séparabilité des données :
* **Régression Logistique (Supervisée)** : Pour classer les billets avec des étiquettes connues.
* **K-Means (Non-Supervisée)** : Pour vérifier si les billets se regroupent naturellement en deux clusters (Vrais vs Faux) sans aide extérieure.

---

## Résultats & Performances

Les modèles ont affiché des performances exceptionnelles, démontrant que les dimensions géométriques sont des descripteurs très puissants.

| Métrique | Régression Logistique | K-Means (Clustering) |
| :--- | :---: | :---: |
| **Exactitude (Accuracy)** | **99.33 %** | 99.00 % |
| **Rappel (Recall - Faux billets)** | **100.00 %** | 99.00 % |
| **Score F1** | **99.48 %** | 99.00 % |

> **Note clé :** Le modèle de Régression Logistique a été retenu pour la production car son **Rappel de 100%** garantit qu'aucune contrefaçon n'est acceptée comme vraie, un critère de sécurité non négociable.

---

## Structure du Dépôt
```text
.
├── data/
│   ├── billets.csv             # Jeu de données d'entraînement
│   └── billets_production.csv  # Billets à prédire (test aveugle)
├── notebooks/
│   └── analyse_billets.ipynb   # Notebook principal (nettoyage, stats, ML)
├── requirements.txt            # Dépendances Python
└── README.md                   # Documentation du projet