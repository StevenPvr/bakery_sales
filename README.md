# Bakery Sales Forecasting

Pipeline Python de prevision des ventes de boulangerie a partir d'un historique de ventes produit. Le projet sert de socle d'experimentation pour transformer des tickets/ventes brutes en series journalieres par produit, entrainer des modeles statistiques, puis evaluer leur qualite predictive et economique.

Le pipeline canonique actuel est centre sur une approche ARIMA produit par produit.

## Objectif

- Nettoyer un fichier de ventes boulangerie brut.
- Construire une demande journaliere par produit.
- Creer des splits temporels train / validation / test.
- Optimiser les hyperparametres ARIMA avec Optuna.
- Evaluer le modele final sur un test out-of-sample.
- Generer des metriques, diagnostics, predictions et artefacts de modele.

## Structure

```text
.
├── main.py                         # Point d'entree canonique
├── src/
│   ├── launch/                     # Orchestration bout en bout
│   ├── data_cleaning/              # Preparation du dataset journalier
│   ├── data_preprocessing/         # Splits temporels et stationnarite
│   ├── optimisation_model/         # Optimisation ARIMA / Optuna
│   ├── evaluation/                 # Evaluation test, diagnostics, gains
│   ├── data_analyse/               # Analyse descriptive de la target
│   └── feature_selection/          # Pipeline SARIMAX experimental
├── tests/                          # Tests unitaires
├── pyproject.toml
└── uv.lock
```

## Installation

Le projet utilise Python `3.13` et `uv`.

```bash
uv sync
```

Puis lancer les commandes via :

```bash
uv run python main.py
```

## Donnees

Les donnees et resultats ne sont pas versionnes dans Git. Le dossier `data/` est ignore volontairement pour eviter de pousser le dataset brut, les modeles et les sorties lourdes.

Le fichier d'entree attendu est :

```text
data/Bakery sales.csv
```

Artefacts principaux generes :

```text
data/data_cleaning/daily_product_arima_2021_2022.csv
data/data_preprocessing/daily_product_arima_train_2021_2022.csv
data/data_preprocessing/daily_product_arima_val_2021_2022.csv
data/data_preprocessing/daily_product_arima_test_2021_2022.csv
data/optimisation_model/arima_by_product_best_params.json
data/optimisation_model/arima_by_product_best_model.pkl
data/evaluation/arima_by_product_test_metrics.json
data/evaluation/arima_by_product_test_predictions.csv
data/evaluation/arima_by_product_model_card.json
```

## Pipeline canonique

Execution complete :

```bash
uv run python main.py
```

Ce point d'entree execute :

1. `src/data_cleaning/main.py`
2. `src/data_preprocessing/main.py`
3. `src/optimisation_model/main.py`
4. `src/evaluation/main.py`

Chaque etape peut aussi etre lancee separement :

```bash
uv run python src/data_cleaning/main.py
uv run python src/data_preprocessing/main.py
uv run python src/optimisation_model/main.py
uv run python src/evaluation/main.py
```

## Analyse et modules experimentaux

Analyse de la serie cible :

```bash
uv run python src/data_analyse/main.py
```

Selection de features SARIMAX :

```bash
uv run python src/feature_selection/main.py
```

Ces modules existent dans le repo, mais le chemin de lancement par defaut reste le pipeline ARIMA produit par produit.

## Tests

Lancer la suite :

```bash
uv run pytest tests/
```

Lancer un test precis :

```bash
uv run python tests/evaluation/test_evaluate_arima_model.py
```

## Hygiene Git

Le `.gitignore` exclut notamment :

- environnements locaux : `.venv/`, `venv/`
- caches Python et pytest
- donnees runtime : `data/`
- resultats et artefacts ML : `.pkl`, `.joblib`, `.parquet`, figures, logs

Le depot doit rester centre sur le code, les tests, la configuration et la documentation. Les donnees et resultats lourds doivent rester en local ou aller dans un stockage dedie.
