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
