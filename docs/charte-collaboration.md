\# CHARTE DE COLLABORATION GIT



\## 1. Objectif



Cette charte définit les règles de collaboration et de gestion des versions au sein d'une équipe utilisant Git. Elle vise à faciliter le travail collectif, améliorer la qualité des livrables et assurer une bonne traçabilité des modifications.



\## 2. Convention de nommage des branches



Chaque branche doit posséder un nom explicite indiquant la nature du travail réalisé.



Les conventions retenues sont :



\- `main` : branche principale contenant les versions validées du projet.

\- `feature/nom-fonctionnalite` : ajout d'une fonctionnalité.

\- `fix/nom-correction` : correction d'une anomalie.

\- `docs/nom-documentation` : modification de la documentation.



Les noms doivent être écrits en minuscules, sans espaces et avec des tirets pour séparer les mots.



\## 3. Règles de commits



Chaque commit doit correspondre à une modification cohérente, limitée et compréhensible.



Les messages de commits doivent être explicites et respecter les préfixes suivants :



\- `feat:` pour l'ajout d'une fonctionnalité.

\- `fix:` pour la correction d'une anomalie.

\- `docs:` pour les modifications de documentation.

\- `refactor:` pour la restructuration du code.

\- `test:` pour les tests.



Exemples :



\- `docs: ajouter le README du projet`

\- `feat: ajouter la gestion des utilisateurs`

\- `fix: corriger une erreur de validation`



Les messages vagues comme « modification » ou « mise à jour » sont à éviter.



\## 4. Critères de revue



Avant toute fusion dans la branche principale, les modifications doivent faire l'objet d'une revue.



La revue doit vérifier :



\- La conformité des modifications avec les objectifs définis.

\- La lisibilité et la cohérence des documents ou du code.

\- Le respect des conventions de nommage.

\- L'absence de fichiers inutiles ou de données sensibles.

\- La présence d'une documentation suffisante.



Toute anomalie détectée doit être corrigée avant la fusion.



