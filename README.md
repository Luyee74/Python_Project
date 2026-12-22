# MarketPulse

Dashboard Python qui compare Amazon (`AMZN`) et Alphabet (`GOOGL`) au S&P 500 (`^GSPC`), sur un an par défaut et jusqu'à cinq ans.

Cadrage du projet : [docs/PROJECT_SCOPE.md](docs/PROJECT_SCOPE.md)

## Installation

Prérequis : Python 3.12 ou plus récent, sous Linux, macOS ou Codespaces.

```bash
bash scripts/setup.sh
```

## Lancement

```bash
bash scripts/run.sh
```

Ouvrir ensuite http://127.0.0.1:8050. Pour travailler sans internet :

```bash
bash scripts/run.sh --sample
```

Aucun identifiant ni clé n'est nécessaire.

## Tests

```bash
bash scripts/check.sh
```

Ce script lance Ruff et pytest, comme la CI. Les tests n'appellent jamais Yahoo Finance.

## Données

- Source : Yahoo Finance, avec la bibliothèque `yfinance`.
- Fréquence journalière, sur cinq ans d'historique. La séance du jour est exclue.
- `data/sample_prices.csv` est un extrait enregistré. Le dashboard l'utilise si Yahoo ne répond pas et affiche alors « DONNÉES D'EXEMPLE ».
- Pour le mettre à jour : `.venv/bin/python -m scripts.make_sample`

## Organisation

| Dossier | Rôle |
|---|---|
| `src/data` | Téléchargement et nettoyage |
| `src/analytics` | Rendements, base 100, écarts avec l'indice |
| `src/app` | Dashboard Dash |
| `scripts` | Installation, lancement, contrôles, extrait |
| `tests` | Tests automatisés |

## Limites

- Les cours des actions tiennent compte des dividendes, pas l'indice `^GSPC`. La comparaison avantage donc un peu les actions.
- Une date où il manque un cours est supprimée pour les trois séries.
- Yahoo Finance n'est pas une source garantie : le service peut être indisponible ou changer.
- Les performances passées ne prédisent pas les performances futures.

## Version

Après la fusion validée dans `main` :

```bash
git tag -a v1.0.0 -m "Version de remise"
git push origin v1.0.0
```
