# Plateforme d'admission et de gestion des cours

Application web qui permet à un candidat de créer un compte, de faire une demande d'admission à un programme, puis de choisir ses cours une fois admis. Les enseignants publient leurs cours, leurs devoirs et leurs notes, et les administrateurs gèrent les admissions et les horaires. Un assistant IA répond aux questions sur les programmes et l'admission.

Projet de stage réalisé en 2024 pour une entreprise, dans un cycle de développement en sprints de deux semaines.

## Modules

**Admission**

- Création de compte pour les candidats.
- Demande d'admission à un programme (DEC, DEP, AEC), avec choix du trimestre.
- Approbation ou refus des candidatures par l'administrateur.
- Connexion des élèves déjà inscrits.

**Inscription aux cours**

- Inscription à un ou plusieurs cours, par sigle.
- Modification, annulation ou abandon d'un cours.
- Gestion des cours par l'administrateur.

**Cours, devoirs et notes**

- Publication des cours et des devoirs par les enseignants.
- Téléchargement des cours par les étudiants.
- Évaluations avec titre, type, note maximale et pondération.
- Attribution des mentions (A, A+, A-, B, B+, etc.).

**Horaires et salles**

- Planification des horaires et affectation automatique des salles.
- Détection des conflits (un professeur ou une salle ne peut pas avoir deux cours en même temps).
- Consultation de l'horaire par les professeurs et les étudiants.

**Assistant IA**

- Réponses aux questions sur les admissions et les programmes.

## Modèle de données

- Cours (sigle, titre, nombre de crédits)
- Session (code, date de début, date de fin)
- Professeur
- GroupeCours (sigle, numéro de groupe, session, professeur)
- Étudiant (code permanent, programme)
- Inscription (étudiant, sigle, groupe, session, note)
- Programme et ContenuProgramme

## Technologies

- Python, Django, SQL
- Streamlit (prototype de l'assistant IA)
- Git, GitHub, Docker, Azure
