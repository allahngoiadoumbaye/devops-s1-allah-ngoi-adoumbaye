# Retour d'expérience — Workflow Git

## Difficulté rencontrée
Lors de cette séance, la principale difficulté a été de structurer les modifications en commits avec le cycle complet de branchement, de relecture et de fusion avec  l'état des références locales et distantes. La prise en main de l'affichage de `git diff` et de la saisie des identifiants distants a également demandé une attention particulière.

## Méthode de résolution
Pour résoudre ces points, j'ai découpé la rédaction de la charte en deux étapes logiques distinctes avec des messages de commit explicites, contrôlé les écarts avec `git diff main..feature/charte-collaboration` avant la fusion, puis utilisé `git merge --no-ff` pour conserver la traçabilité de la branche dans l'historique de `main`.

## Pratique DevOps retenue
La pratique DevOps retenue est l'isolation systématique du travail sur des branches dédiées couplée à des commits atomiques et à une revue systématique avant fusion sur la branche principale, afin de garantir la lisibilité de l'historique et la fiabilité du dépôt partagé.
