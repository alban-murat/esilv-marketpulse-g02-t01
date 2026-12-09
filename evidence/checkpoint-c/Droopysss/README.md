# Checkpoint C – Droopysss

**Étudiant :** Alexis Jacques  
**GitHub :** @Droopysss  
**Groupe :** G02 – T01  
**Projet :** ESILV MarketPulse  
**Rôle :** Membre 3 – Dashboard Dash (TD11), reviewer TD12  
**Statut :** COMPLETE

## 1. Mes contributions

### TD09 – Bloomberg Introduction

- Contribution à la documentation du mapping des champs Bloomberg.
- PR #17 : `docs(bloomberg): document canonical field mapping`, fusionnée dans `main`.

### TD10 – Bloomberg Provider

- Intégration du fournisseur Bloomberg développé par l'équipe.
- Utilisation du mode autorisé `APPROVED_SAMPLE`, à partir des données JSON locales.
- Aucune donnée Bloomberg LIVE n'est revendiquée.

### TD11 – Dash Dashboard

- Développement du fichier `src/dashboard.py`.
- Utilisation du snapshot commun fourni par `build_market_snapshot(provider="bloomberg")`.
- Affichage de quatre indicateurs : rendement AAPL, rendement SP500, performance relative et période observée.
- Graphique comparatif des performances en Base 100.
- Ajout des interactions : mode clair/sombre et affichage/masquage du benchmark.
- Aucun recalcul des indicateurs financiers dans le dashboard.
- PR #20 : `feat(dashboard): add interactive market view`, approuvée par PAULCO6 et fusionnée dans `main`.

### TD12 – Integration & Release

- Code Review de la PR #21 de PAULCO6.
- Demande de conservation de la documentation README initiale, puis vérification de la correction.
- Validation des tests TD10, TD11 et TD12.
- Vérification de l'exécution finale depuis un clone Git neuf et un environnement Python virtuel propre.

## 2. Captures justificatives

| Fichier | Justification |
|---|---|
| `01_final_market_data.png` | Données financières finales et source Bloomberg APPROVED_SAMPLE |
| `02_dash_dashboard.png` | Dashboard avec quatre KPI, graphique Base 100 et fournisseur |
| `03_final_pull_request.png` | PR #20 approuvée et fusionnée |
| `04_reproducible_run.png` | Exécution du CLI et du dashboard depuis un clone propre avec un environnement virtuel |

## 3. Tests et reproductibilité

Les commandes suivantes ont été exécutées avec succès :

```bash
python td10_validation.py
python td11_snapshot_validation.py
python td12_release_validation.py
python src/main.py
python src/dashboard.py
```

L'installation des dépendances avec `python -m pip install -r requirements.txt` a également réussi dans un environnement virtuel neuf.

**Résultats :**
- Tous les tests TD10, TD11 et TD12 ont réussi.
- Le CLI fonctionne avec Yahoo Finance.
- Le dashboard fonctionne avec Bloomberg `APPROVED_SAMPLE`.
- Le snapshot Bloomberg contient 21 dates communes pour AAPL et SP500.

## 4. Limites

Bloomberg LIVE n'est pas activé dans cet environnement. Le dashboard utilise les données d'exemple autorisées (`APPROVED_SAMPLE`). Le CLI utilise Yahoo Finance par défaut ; les deux affichages peuvent donc présenter des périodes et des performances différentes.

Aucune donnée LIVE fictive ni aucun identifiant sensible n'a été ajouté aux preuves.