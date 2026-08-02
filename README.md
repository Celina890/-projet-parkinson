
================================================================================
                ANALYSE DE DONNEES CLINIQUES - PARKINSON
================================================================================
Projet de preparation au stage en recherche neurologique - EDR
Auteur : Celina Benhaddad
L3 Informatique - UPJV
================================================================================

1. CONTEXTE
------------
Ce projet a ete realise dans le cadre de ma preparation a un stage en centre
de recherche neurologique (EDR - Entrepot de Donnees de Recherche). Il
demontre ma capacite a manipuler des donnees medicales, a les structurer
dans une base de donnees et a generer des visualisations exploitables par
des chercheurs.

2. OBJECTIFS DU PROJET
----------------------
- Telecharger un jeu de donnees cliniques public sur la maladie de Parkinson
- Nettoyer et structurer les donnees brutes
- Creer des stades cliniques a partir des scores moteurs
- Stocker les donnees dans une base de donnees SQLite
- Executer des requetes SQL pour extraire des statistiques
- Generer 3 graphiques d'analyse statistique

3. SOURCE DES DONNEES
---------------------
Dataset : Parkinsons Telemonitoring
Source   : UCI Machine Learning Repository
URL      : https://archive.ics.uci.edu/static/public/189/parkinsons+telemonitoring.zip
Patients : 42 patients, 5875 enregistrements
Variables : age, sexe, scores UPDRS, mesures vocales...

4. CE QUE J'AI APPRIS / MISE EN PRATIQUE
----------------------------------------
- Manipulation de donnees medicales avec pandas
- Nettoyage : suppression doublons, gestion des valeurs manquantes
- Categorisation en stades cliniques (Leger, Modere, Avance, Severe)
- Creation d'une base de donnees SQLite et requetes SQL
- Visualisations statistiques avec matplotlib et seaborn
- Automatisation du pipeline complet en Python

5. RESULTATS OBTENUS
--------------------
Statistiques par stade de maladie :
-----------------------------------
 Stade     | Patients | Age moyen | Score moteur moyen
-----------+----------+-----------+-------------------
 Leger     | 1 607    | 60.3 ans  | 11.38
 Modere    | 3 269    | 65.6 ans  | 22.46
 Avance    |   999    | 69.4 ans  | 33.44

Graphiques generes :
--------------------
- distribution_stades.png : repartition des patients par stade
- age_vs_motor.png : correlation age / score moteur
- boxplot_sexe.png : comparaison du score moteur entre hommes et femmes

6. TECHNOLOGIES UTILISEES
-------------------------
- Python (pandas, sqlite3, matplotlib, seaborn)
- SQL (SQLite)
- Google Colab / environnement Python

7. COMMENT EXECUTER LE PROJET
-----------------------------
Option 1 : Google Colab
  - Ouvrir colab.research.google.com
  - Importer le notebook analyse_parkinson.ipynb
  - Executer la cellule (Ctrl+Entree)

Option 2 : En local
  - pip install pandas matplotlib seaborn
  - python analyse_parkinson.py

8. LIEN AVEC LE STAGE EN EDR
----------------------------
Ce projet demontre les competences directement applicables en stage :
- Nettoyage de donnees de sante
- Interrogation de bases de donnees (SQL)
- Creation d'outils de visualisation pour les chercheurs
- Compréhension du vocabulaire clinique (UPDRS, stades)

9. AUTEUR
---------
Celina Benhaddad
L3 Informatique - UPJV
Ancienne etudiante en L1 Medecine
Mail : celina.benhaddad@etud.u-picardie.fr
GitHub : [votre lien]
