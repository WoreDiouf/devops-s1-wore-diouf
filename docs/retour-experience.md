# Retour d'expérience – Mise en place d'un flux Git collaboratif

## Difficulté rencontrée
Au démarrage du projet, la principale difficulté a concerné la synchronisation initiale entre le dépôt local et le dépôt distant sur GitHub, notamment la création préalable du fichier `README.md` avant le premier envoi (`git push`) ainsi que la gestion des accents dans le nommage des répertoires sous Windows. De plus, découper la rédaction de la charte en plusieurs commits distincts demandait une rigueur inhabituelle par rapport à un envoi global.

## Méthode de résolution
Pour résoudre ces blocages, j'ai procédé méthodiquement : création explicite du fichier `README.md` avant son indexation avec `git add`, vérification systématique de l'état du dépôt via `git status` et `git branch -vv`, et utilisation d'un nom de dépôt sans accent sur GitHub. J'ai ensuite structuré la charte en deux étapes logiques afin de produire deux commits atomiques clairs sur la branche dédiée.

## Pratique DevOps retenue
La pratique essentielle retenue est l'isolation du travail sur une branche de fonctionnalité (`feature/charte-collaboration`) couplée à une revue via Pull Request avant toute fusion dans `main`. Cette approche garantit la traçabilité de l'historique et protège la branche principale contre les erreurs directes.
