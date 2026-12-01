# data-quality-checks

Projet d'apprentissage et de portfolio : analyse statistique des
anomalies et de la dérive d'un jeu de données réel (taxis NYC TLC).

## Environnement
- VM Ubuntu 24.04, Docker : MySQL 8.4 (exercices du livre, base
  Sakila) et PostgreSQL 16 (projet). Python 3.12 géré par uv.

## Dossiers
- `sql-exercises/` : mes exercices de Learning SQL. N'y écris jamais
  de solution à ma place.
- `JOURNAL.md` : mon journal d'apprentissage, rédigé par moi.

## Commandes
- `docker compose up -d` : démarrer les bases
- `uv run pytest` : lancer les tests

## Conventions
- Messages de commit en anglais, au présent (« Add drift test »).
- Aucun secret dans le dépôt : mots de passe dans `.env`.