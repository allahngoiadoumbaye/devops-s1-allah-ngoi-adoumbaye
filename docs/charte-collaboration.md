# Charte de Collaboration Git

## 1. Convention de nommage des branches
Toute modification est développée sur une branche dédiée créée depuis `main` selon le format `<type>/<description-courte>` :
- `feature/<nom>` : nouvelle fonctionnalité ou document (ex. `feature/charte-collaboration`).
- `fix/<nom>` : correction d'un bug ou d'une erreur.
- `docs/<nom>` : mise à jour de documentation.
- `hotfix/<nom>` : correctif urgent sur la branche principale.

## 2. Règles de commits
Les commits doivent être **atomiques** (une seule modification logique par commit), clairs et rédigés à l'impératif selon le format `<type>: <description>` (`feat:`, `docs:`, `fix:`, `chore:`).

## 3. Critères de revue
Avant toute fusion dans `main`, la revue (Pull Request / Merge Request ou relecture par un pair / `git diff`) vérifie :
- La conformité du nom de branche et la clarté des messages de commit.
- L'absence de mots de passe, tokens, clés privées ou données sensibles.
- Le respect de l'arborescence et de la lisibilité du document.

## 4. Traitement des conflits
En cas de conflit lors d'une mise à jour ou d'une fusion :
1. Récupérer les changements distants (`git fetch origin`) et synchroniser la branche (`git merge origin/main` ou `git rebase origin/main`).
2. Résoudre les marqueurs de conflit (`<<<<<<<`, `=======`, `>>>>>>>`) en conservant la logique attendue.
3. Vérifier l'état du dépôt, marquer le conflit résolu (`git add docs/charte-collaboration.md`) et finaliser le commit ou le rebase.

## 5. Definition of Done
Une tâche est considérée comme terminée lorsque :
- Les fichiers attendus sont créés à leur emplacement exact.
- Les commits sont atomiques, explicites et poussés sur le dépôt distant.
- La relecture ou le contrôle `git diff` est validé sans conflit.
- La branche est fusionnée dans `main` et le clone de vérification est conforme.
