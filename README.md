# groupe-50-taches

Application web de suivi de tâches, utilisable dans un navigateur.

## Fonctionnalités

- Ajouter une tâche avec le bouton « Ajouter » (un champ vide est ignoré)
- Cliquer sur une tâche pour la barrer
- Compteur du nombre de tâches restantes

## Fichiers

- `index.html` : structure de la page
- `style.css` : mise en forme
- `script.js` : comportement de l'application
## Répartition de l'équipe

| Rôle | Branche | Fichier | AKOUTE LEVI | levi-akoute |
|---|---|---|---|---|
| M1 – HTML | feature-html | index.html | Prénom Nom | levi-akoute |
| M2 – CSS | feature-css | style.css | Prénom Nom | levi-akoute |
| M3 – JavaScript | feature-js | script.js | Prénom Nom | levi-akoute |
| M4 – Intégration | feature-readme | README.md | Prénom Nom | levi-akoute |
## Etat de l'integration continue

![CI](https://github.com/levi-akoute/groupe-50-taches/actions/workflows/ci.yml/badge.svg)

## Commandes Docker

Lancer l'application :

    docker compose up -d --build

Puis ouvrir http://localhost:8080

Arreter l'application :

    docker compose down