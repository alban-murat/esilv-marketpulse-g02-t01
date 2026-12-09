# ESILV MarketPulse

Application financiere multi-sources (Yahoo Finance & Bloomberg) produisant un contrat canonique partage entre CLI et Dash.

- **Course:** MESIFI472326 - Python, Git, Linux
- **School:** ESILV - A4

## 1. Resultats et indicateurs
- **Instrument :** AAPL
- **Benchmark :** SP500
- **Indicateurs :** dates communes alignees, rendements, performance relative et series en Base 100.

## 2. Installation et execution
```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python src/main.py
python src/dashboard.py
```

## 3. Modes Bloomberg
- `APPROVED_SAMPLE` : echantillon JSON local reproductible (`data/sample/bloomberg_reference_sample.json`).
- `LIVE` : hook dans `src/providers/bloomberg_provider.py` (`NotImplementedError` sans session API autorisee).

## 4. Validations
- `python td10_validation.py`
- `python td11_snapshot_validation.py`
- `python td12_release_validation.py`
