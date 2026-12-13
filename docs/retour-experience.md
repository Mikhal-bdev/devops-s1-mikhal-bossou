# Retour d'expérience

## Difficulté rencontrée

Au début, je ne comprenais pas pourquoi le dépôt central créé avec `git init --bare` ne contenait ni `README.md` ni le dossier `src`, alors que le push avait réussi. J'ai cru que mes fichiers n'avaient pas été envoyés. J'avais aussi tendance à confondre `git add`, `git commit` et `git push`.

## Méthode de résolution

J'ai demandé à l'IA de me guider et celui-ci m'a proposé d'interroger directement le dépôt bare avec `git log` et `git ls-tree`, puis de le cloner dans un nouveau dossier. Les fichiers et l'historique étaient bien présents : un dépôt bare conserve les objets Git mais n'a pas de répertoire de travail. J'ai également retenu le rôle de chaque commande : `add` prépare, `commit` enregistre localement et `push` partage avec l'équipe.

## Pratique DevOps retenue

Je retiens le travail en branches courtes avec des commits atomiques, suivi d'une relecture avant la fusion dans `main`. Cette pratique rend les changements faciles à comprendre, permet de détecter les erreurs tôt et favorise le partage des connaissances. Elle fait aussi du dépôt Git une source de vérité commune, sur laquelle une chaîne d'intégration continue pourra s'appuyer.
