# NianzeuHub — API FastAPI

Service backend Python du projet de découverte de talents [NianzeuHub](https://github.com/Nestorservice/nianzeuhub). Le dépôt contient l’application FastAPI, la configuration PostgreSQL et des requêtes de référence pour Bruno.

## Points d’entrée

- `backend/app/main.py` : application FastAPI, route d’accueil et branchement du routeur API.
- `backend/Dockerfile` : image Python 3.11 et démarrage avec Uvicorn.
- `docker-compose.yml` : service API (port 8000) et base PostgreSQL.
- `bruno-collection/` : exemples de requêtes ; `docs/blueprint.md` : périmètre de conception.

## Aperçu local

Depuis la racine, fournissez votre propre configuration de développement conformément au fichier Compose et aux paramètres de l’application, puis utilisez `docker compose up --build`. La racine de l’API est exposée sur `http://localhost:8000/` par la configuration fournie. Gardez les identifiants de la base et de l’application dans votre environnement local, hors du dépôt. La connexion à la base et le parcours complet ne sont pas validés par cette documentation.
