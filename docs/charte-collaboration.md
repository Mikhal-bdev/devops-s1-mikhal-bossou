# Charte de collaboration

## 1. Nommage des branches

- `main` : version stable, toujours utilisable.
- `feature/<sujet>` : nouvelle fonctionnalité.
- `fix/<sujet>` : correction d'un défaut.
- `docs/<sujet>` : documentation seule.

Le sujet est écrit en minuscules, sans accents, avec des tirets (ex. `feature/charte-collaboration`). Les branches sont courtes et supprimées après fusion.

## 2. Règles de commits

- Un commit = une seule intention (commit atomique).
- Message commençant par un verbe à l'infinitif : « Ajouter », « Corriger », « Documenter ».
- Première ligne de 72 caractères maximum ; détails éventuels après une ligne vide.
- Relire `git diff --cached` avant de valider.
- Ne jamais versionner de mot de passe, token ou fichier d'environnement.

## 3. Critères de revue

Toute fusion dans `main` passe par une Pull Request relue par une autre personne, qui vérifie que :

- le changement répond au besoin annoncé et reste limité à ce sujet ;
- les messages de commits sont explicites ;
- la documentation est à jour et compréhensible par un tiers ;
- aucun secret ni fichier inutile n'est ajouté.

Les remarques portent sur le travail, pas sur la personne.

## 4. Traitement des conflits

1. Mettre `main` à jour : `git switch main` puis `git pull`.
2. Intégrer `main` dans la branche : `git switch feature/<sujet>` puis `git merge main`.
3. Ouvrir les fichiers signalés, choisir le bon contenu et retirer les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`.
4. En cas de doute, échanger avec l'auteur de l'autre modification.
5. Vérifier, puis `git add` et `git commit`. Ne jamais forcer un push sur `main`.

## 5. Definition of Done

Un changement est terminé lorsque :

- [ ] le besoin demandé est couvert ;
- [ ] le résultat a été vérifié ;
- [ ] la documentation est à jour ;
- [ ] la Pull Request est relue et approuvée ;
- [ ] la branche est fusionnée dans `main` et `main` est publiée ;
- [ ] un clone neuf contient les fichiers et l'historique attendus.
