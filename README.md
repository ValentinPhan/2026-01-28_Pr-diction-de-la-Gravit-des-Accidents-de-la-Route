# 2026-01-28_Pr-diction-de-la-Gravit-des-Accidents-de-la-Route

En tant que développeur IA, le développeur IA collecte et analyse les données ouvertes d'accidents corporels (base BAAC). Il nettoie et transforme les données via un pipeline ETL (gestion des valeurs manquantes, jointures multi-tables, création de features). Il réalise une analyse exploratoire pour identifier les facteurs de risque. Il entraîne et évalue plusieurs modèles de classification pour prédire la gravité des accidents. Il développe une API REST avec FastAPI exposant les endpoints de prédiction. Il développe l'application web frontend (technologie au choix) avec une interface permettant de saisir les caractéristiques d'un accident et d'afficher la prédiction de risque. Il documente l'API et le code source.

https://plotly.com/python/plotly-express/
https://fastapi.tiangolo.com/
https://shap.readthedocs.io/en/latest/
https://dash.plotly.com/

Contexte du projet
Chaque année, la France enregistre environ 50 000 accidents corporels de la circulation routière.

L’Observatoire National Interministériel de la Sécurité Routière (ONISR) collecte et publie ces données via les Bulletins d’Analyse des Accidents Corporels (BAAC).

Objectif du projet
Développer un modèle de machine learning capable de prédire la gravité d’un accident en fonction de ses circonstances :

Lieu
Heure
Conditions atmosphériques
Type de route
Une fois le modèle entraîné, il sera déployé via une API REST et une interface web.

---

Planning du projet (A titre indicatif)
| J1 | Collecte & Découverte | Télécharger les données, explorer la structure |

| J2 | Nettoyage & ETL | Nettoyer, transformer, joindre les tables |

| J3 | EDA & Feature Engineering | Analyser, visualiser, créer des features |

| J4 | Modélisation | Entraîner et évaluer les modèles |

| J5 | API & Front-end | Déployer l’API et créer l’interface |

---

Jour 1 : Collecte & Découverte
Source principale
Base BAAC

https://www.data.gouv.fr/fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere-annees-de-2005-a-2024/

Fichiers à télécharger pour 2024
Caract_2024.csv
Usagers_2024.csv
Lieux_2024.csv
Vehicule_2024.csv (optionnel)
Ajouter ensuite 2 à 3 années supplémentaires pour augmenter le volume de données.

Télécharger également la documentation PDF disponible sur la page.

Questions à se poser
Où se trouvent les coordonnées GPS ?
Où se trouve l’information sur la gravité des victimes ?
Comment relier les différents fichiers entre eux ?
---

Jour 2 : Nettoyage & ETL
Transformer les données brutes en un dataset propre et exploitable.

Points d’attention
Les coordonnées GPS ne sont pas toujours renseignées ou valides
Certaines valeurs manquantes ne sont pas codées comme des NaN classiques
Les informations de date et d’heure sont réparties sur plusieurs colonnes
Un accident peut impliquer plusieurs véhicules et plusieurs victimes
---

Jour 3 : EDA & Feature Engineering
Analyser le dataset :
distributions
corrélations
patterns temporels et géographiques
Visualiser les données (cartes, graphiques, etc.)
Créer des features pertinentes pour la prédiction
Définir la variable cible :
binaire ?
multi-classe ?
---

Jour 4 : Modélisation
Préparer les données pour le machine learning :
encodage
split train/test
gestion du déséquilibre des classes
Entraîner et comparer plusieurs modèles
Évaluer les performances avec des metrics adaptées
Analyser l’importance des features
---

Jour 5 : API & Front-end
API (FastAPI)
Créer une API REST avec les endpoints suivants :

GET /health — vérification du statut
POST /predict — prédiction de la gravité
Front-end
Créer une interface web (au choix) :

React
Vue
Streamlit
Gradio
autre
L’interface doit permettre :

de saisir les caractéristiques d’un accident
d’afficher la prédiction de gravité
Bonus (optionnel)

Pour ceux qui avancent vite, enrichissez votre dataset avec des données externes :

Météo historique via l'API Open-Meteo (gratuite, sans clé)
Distance aux services d'urgence (dataset data.gouv.fr)
Temps de trajet routier via l'API OSRM

Modalités pédagogiques
En groupe ou individuel (pour ceux n'ayant pas d'alternance)

En groupe pour ceux ayant une alternance (Lyon / Lille)

Modalités d'évaluation
• Présentation orale : expliquer les choix techniques et les résultats
• Qualité du code et de la documentation
• Pertinence de l'analyse et du feature engineering
• Performance du modèle et justification des choix
Livrables
• Code source organisé (notebooks + scripts)
• Dataset nettoyé
• Modèle entraîné sauvegardé
• API fonctionnelle
• Front-end fonctionnel
• README avec instructions
Critères de performance
- Étude cohérente et méthodologie maîtrisée  
- Modèle de machine learning évalué avec des métriques adaptées  
- Analyse des performances (F1-score, recall, etc.)  
- Interprétation du modèle (feature importance, SHAP)  
- Modèle ML embarqué dans une application fonctionnelle  
- API REST opérationnelle  
- Interface front-end connectée à l’API
