# Checkpoint C – josephineSov

- Nom : Joséphine Sauvé
- GitHub : @josephineSov
- Groupe / équipe : G02 – T01
- Dépôt : `esilv-marketpulse-g02-t01`
- Rôle TD11 / TD12 : membre 2 (snapshot commun), relu par le membre 1 (alban-murat)
- Statut : **COMPLETE**

## Ma Pull Request

- PR #19 `feat(snapshot): build_market_snapshot partagé par le CLI et Dash` : `main` ← `feature/market-snapshot-cli`.
- Relue et approuvée par alban-murat, puis fusionnée dans `main` (commit `ac7df72`).

| Commit | Message |
|---|---|
| `8d6dcd9` | `feat(snapshot): add build_market_snapshot and print_market_snapshot` |
| `5c550fa` | `test(snapshot): add TD11 snapshot validation (0, 1, 2 common dates)` |

## Preuves requises

| Fichier | Contenu |
|---|---|
| `01_final_market_data.png` | `python src/main.py` sur le `main` final : `Provider: Yahoo Finance`, AAPL +0.96 %, SP500 -3.88 %, performance relative +4.84 points (21 séances alignées, 2026-11-09 → 2026-12-08) |
| `02_dash_dashboard.png` | `python src/dashboard.py` : provider `Bloomberg APPROVED_SAMPLE`, 1 month, Daily, trois KPI, carte « Observed Period » (21 dates communes), graphique base 100 avec AAPL et SP500 |
| `03_final_pull_request.png` | ma PR #19 : description, approbation d'alban-murat, statut **Merged** |
| `04_reproducible_run.png` | clone neuf (`mp-test`), `python -m venv .venv`, activation, `pip install -r requirements.txt`, puis `python src/main.py` qui s'exécute |

## TD09 – Bloomberg introduction

- Vérification des échantillons approuvés (`bloomberg_reference_sample.json`, `bloomberg_reference_expected.json`) : `access_mode: approved_sample`, `is_live_bloomberg_output: false`.
- Exercice de normalisation résolu (types `float` / `int`, ticker canonique `AAPL` au lieu de `AAPL US Equity`) : notes sur ma branche personnelle `josephineSauve`.

## TD10 – Bloomberg provider

- Provider réalisé par l'équipe (PR #17 et #18). Identifiants vérifiés : `AAPL` → `AAPL US Equity`, `SP500` → `SPX Index`.

## TD11 – Snapshot commun (ma contribution)

Dans `src/main.py` :

- `build_market_snapshot(provider=PROVIDER)` : charge `instruments.json`, acquiert les deux séries avec le même provider, la même période et la même fréquence, aligne les dates avec `align_series()`, calcule les indicateurs **une seule fois** et renvoie un dictionnaire.
- `print_market_snapshot(snapshot)` : affichage terminal, sans calcul financier.
- `main()` protégé par `if __name__ == "__main__":` : aucun calcul n'est déclenché à l'import.
- `ValueError` si les séries alignées ont moins de 2 dates communes : un rendement demande au moins un point de départ et un point d'arrivée.
- Racine du dépôt ajoutée à `sys.path` : `from src.main import build_market_snapshot` fonctionne depuis la racine.
- Provider `"bloomberg"` (mode `APPROVED_SAMPLE`) ajouté à côté de `"yahoo"` et `"csv"`.

Le dashboard (PR #20, Droopysss, relu par PAULCO6) consomme ce snapshot sans appeler de provider ni recalculer de rendement.

## Tests

- `python td11_snapshot_validation.py` : 0 et 1 date commune refusées (`ValueError`), 2 dates communes valides avec toutes les clés (+10 %, +5 %, +5 points), snapshot réel `APPROVED_SAMPLE` avec 21 dates communes identiques pour les deux séries.
- `python td12_release_validation.py` (PR #21, PAULCO6) : cohérence CLI / Dash OK sur le `main` final.
- `python td07_validation.py` et `python td10_validation.py` : toujours OK après mon changement.

## Mode fournisseur et limites

- **Bloomberg LIVE non opérationnel** : le hook `fetch_bloomberg_prices("AAPL", mode="LIVE")` lève `NotImplementedError: Live mode not currently active.` Un accès au Terminal (salle A501 ou Splashtop) ne rend pas `blpapi` accessible depuis cet environnement Python.
- **Chemin reproductible autorisé : `APPROVED_SAMPLE`**, utilisé par le dashboard.
- Le CLI utilise Yahoo Finance par défaut (`PROVIDER = "yahoo"`). Les chiffres de `01` (Yahoo, données récentes) et de `02` (Bloomberg APPROVED_SAMPLE, septembre 2026) sont donc différents : ce sont deux sources et deux périodes différentes, pas une incohérence de calcul.
- Aucun secret, identifiant personnel ou `.venv` n'est commité.
