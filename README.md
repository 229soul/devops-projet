# devops-projet

## Auteurs
- Dan Agossa (`@229soul`)
- [Nom de ton binôme]

## Description
API REST Node.js / Express avec pipeline CI/CD GitHub Actions :
- **CI :** lint (`eslint`) et tests (`node --test`) sur Node 22 et 24.
- **Staging :** déploiement auto sur le port `3001`.
- **Production :** déploiement avec approbation sur le port `3002` + release auto.
- **Rollback :** restauration rapide via le workflow `rollback.yml`.

## Routes principales
- `GET /` : version de l'application
- `GET /health` : état du service
- `GET /tasks` : liste des tâches (`?done=true|false`)
- `POST /tasks` : ajoute une tâche (`title`, `priority`)
- `PATCH /tasks/:id` : modifie le statut `done`
- `DELETE /tasks/:id` : supprime une tâche
- `GET /stats` : statistiques (`total`, `done`, `todo`)









------------------------------------------------------------------------

## Démarrage rapide
```bash
npm install
npm test
npm start
```bash
npm ci          # installe exactement les versions du package-lock.json
npm run lint    # vérifie le style du code
npm test        # lance les 12 tests
npm start       # démarre l'API sur http://localhost:3000
```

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
```
