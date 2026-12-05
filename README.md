# MLOps Lab 01

## Description

Projet pratique de mise en place d'un pipeline MLOps pour la prédiction du churn client.

## Technologies

* Python
* FastAPI
* Scikit-learn
* Pandas
* NumPy
* Git

## Fonctionnalités

* Génération de données synthétiques.
* Entraînement d'un modèle de Machine Learning.
* API de prédiction avec FastAPI.
* Monitoring de Data Drift.



\## CI/CD - GitFlow



Mise en place d'un workflow GitHub Actions comprenant trois jobs :



\- CI : validation du code Python.

\- ML Validation : exécution du pipeline DVC et vérification du F1-score.

\- CD : simulation de livraison vers l'environnement staging.



Le workflow adapte son exécution selon les branches GitFlow.

