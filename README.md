# devops-projet

# devops-projet

[![CI/CD](https://github.com/229soul/devops-projet/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/229soul/devops-projet/actions/workflows/ci-cd.yml)

## Auteur
- Dan Agossa (`@229soul`)

## Description
API REST Node.js / Express avec pipeline CI/CD GitHub Actions :
- **CI :** lint (`eslint`) et tests unitaires (`node --test`) sur Node 22 et 24 avec contrôle de couverture.
- **Staging :** déploiement automatique sur le port `3001` avec test de fumée (`/health`).
- **Production :** déploiement sur le port `3002` après approbation + création automatique de release.
- **Rollback :** restauration rapide en production via le workflow `rollback.yml`.
- **Maintenance (Dependabot) :** analyse hebdomadaire (`weekly`) des dépendances `npm` et `github-actions` avec ouverture automatique de Pull Requests testées par la CI.

## Démarrage rapide

```bash
npm ci          # installe exactement les versions du package-lock.json
npm run lint    # vérifie le style du code
npm test        # lance les tests unitaires
npm start       # démarre l'API sur http://localhost:3000


## Routes

| Route | Rôle | Réponses |
| --- | --- | --- |
| `GET /` | Message et version déployée | 200 |
| `GET /health` | État de l'application | 200 |
| `GET /tasks` | Liste des tâches | 200 |
| `POST /tasks` | Crée une tâche à partir de `{ "title": "..." }` | 201, 400 |
| `GET /tasks/:id` | Lit une tâche | 200, 404 |
| `PATCH /tasks/:id` | Modifie `done` à partir de `{ "done": true }` | 200, 400, 404 |
| `DELETE /tasks/:id` | Supprime une tâche | 204, 404 |

Les tâches sont gardées en mémoire : la liste repart à zéro à chaque redémarrage.
La version affichée par `GET /` vient de la variable d'environnement `APP_VERSION`.

## Exemples

```bash
curl -s localhost:3000/tasks
curl -s -X POST localhost:3000/tasks -H 'Content-Type: application/json' -d '{"title":"Préparer la démo"}'
curl -s -X PATCH localhost:3000/tasks/1 -H 'Content-Type: application/json' -d '{"done":true}'
curl -s -X DELETE localhost:3000/tasks/1 -o /dev/null -w '%{http_code}\n'

