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


## 5. Traitement des conflits

En cas de conflit entre plusieurs modifications, la procédure suivante doit être appliquée :

1. Identifier les fichiers concernés avec `git status`.
2. Examiner les modifications en conflit.
3. Comparer les différentes versions.
4. Conserver ou combiner les modifications appropriées.
5. Supprimer les marqueurs de conflit.
6. Ajouter les fichiers corrigés avec `git add`.
7. Terminer l'opération Git en cours.

Les conflits doivent être résolus avec prudence afin de préserver les contributions de chaque membre de l'équipe.

## 6. Definition of Done (DoD)

Une tâche est considérée comme terminée lorsque les conditions suivantes sont respectées :

- Les exigences de la tâche sont satisfaites.
- Les fichiers sont correctement organisés et documentés.
- Les modifications sont enregistrées dans Git.
- Les commits possèdent des messages explicites.
- Les vérifications nécessaires ont été effectuées.
- Les modifications ont été présentées pour revue.
- Les anomalies et conflits éventuels ont été corrigés.
- La fusion dans `main` a été réalisée avec succès.
- Les modifications ont été publiées sur le dépôt distant.

## 7. Engagement des contributeurs

Chaque contributeur s'engage à respecter les règles établies, à communiquer clairement sur ses modifications et à participer à l'amélioration continue de la qualité du projet.
