# PrediMBDS

API de prédiction (FastAPI + scikit-learn, jeu de données Iris) — projet fil rouge du cours DevOps, Master 2 MBDS, ESATIC.

## Démarrage

```bash
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
python train.py          # entraîne le modèle -> model/model.joblib
ruff check .
python -m pytest -q
uvicorn app.main:app --reload   # http://127.0.0.1:8000/docs
```

## Points d'accès

| Méthode | Chemin     | Rôle                       |
|---------|------------|----------------------------|
| GET     | `/health`  | contrôle de santé          |
| GET     | `/version` | version déployée           |
| POST    | `/predict` | prédiction de l'espèce     |
| GET     | `/metrics` | métriques Prometheus (ch. 6) |

## Flux de travail

GitHub Flow : `main` toujours déployable et protégée, branches courtes (`feat/...`, `fix/...`) fusionnées par pull request relue. Messages au format Conventional Commits, versions SemVer.
