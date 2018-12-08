---
title: Présentation du Projet
---


# Contexte

En 2016, Google a proposé via la plateforme Kaggle une défi: Prédire le prix d'une course de taxi 
de la ville de New York sachant très peu d'informations sur le client (principalement où et quand a lieu 
la course).

# Données initiales

Le jeu de donnée contient environ 400 milions d'éléments dont les caractéristiques sont les suivantes:

- un identifiant unique [chaîne de caractères]
- l'heure de la course [Date UTC à la seconde près]
- longitude et latitude du point d'acceuil (Valeur manquante: *0*)
- longitude et lattitude du point de dessert (Valeur manquante: *0*)
- prix de la course 
- nombre de passagers

Les données sont donc de type *événementiel*. On va donc en premier lieu les agréger temporellement pour
obtenir une granularité régulière (jour/semaine/mois).

# Objectifs du projet 

- Gérer un jeu de données de taille moyenne avec les outils adaptés
- Croiser des données de manière efficace
- Gérer de manière collaborative le développement
- Proposer des modèles en ayant privilégiant les démarches automatisées
