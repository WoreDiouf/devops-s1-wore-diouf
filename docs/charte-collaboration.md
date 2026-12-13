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
