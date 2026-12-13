# Charte de collaboration Git & DevOps

## 1. Convention de nommage des branches
* `main` : branche principale, toujours stable et prête pour la livraison.
* `feature/<nom-court>` : développement d'une nouvelle fonctionnalité ou documentation (ex. `feature/charte-collaboration`).
* `fix/<nom-court>` : correction d'un bug ou d'une anomalie (ex. `fix/lien-readme`).
* `docs/<nom-court>` : mise à jour uniquement documentaire.

## 2. Règles de commits
* Chaque commit doit être **atomique** (une seule modification logique par commit).
* Format recommandé (Conventional Commits) : `<type>: <description courte à l'impératif>`
  * `feat:` ajout d'une fonctionnalité
  * `fix:` correction d'un bug
  * `docs:` ajout ou modification de documentation
  * `chore:` tâche technique ou configuration
* Ne jamais commiter de secrets, mots de passe, tokens ou fichiers temporaires.

## 3. Critères de revue (Pull Request / Merge Request)
* Aucun push direct sur `main` : toute modification passe par une branche dédiée et une revue.
* Le code ou la documentation est lisible, structuré et respecte la convention de nommage.
* L'historique de la branche contient des commits clairs et atomiques.
* Au moins une validation d'un pair (ou relecture complète via `git diff`) est requise avant fusion.

## 4. Traitement des conflits
* Avant de demander une revue, mettre à jour sa branche avec `main` (`git fetch origin` puis `git merge origin/main` ou `git rebase origin/main`).
* En cas de conflit, analyser les blocs marqués (`<<<<<<<`, `=======`, `>>>>>>>`), conserver les changements pertinents en accord avec l'auteur concerné, tester le résultat, puis valider la résolution par un commit propre.

## 5. Definition of Done (DoD)
Une tâche est considérée comme terminée uniquement lorsque :
* Tous les critères fonctionnels ou documentaires de la demande sont remplis.
* Les commits sont atomiques et respectent la convention du projet.
* La revue de code a été effectuée et approuvée sans remarque bloquante.
* La branche est fusionnée dans `main` et vérifiée après intégration.
