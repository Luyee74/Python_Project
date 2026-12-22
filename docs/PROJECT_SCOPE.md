# Cahier des charges MarketPulse

**Statut : à valider par l'instructeur.** Les mentions « À COMPLÉTER » sont à remplir par l'équipe.

## 1. Équipe

- Groupe et numéro d'équipe : À COMPLÉTER
- Référent : À COMPLÉTER
- Dépôt GitHub : À COMPLÉTER
- Date de validation : À COMPLÉTER

| Membre | Rôle | Relit |
|---|---|---|
| À COMPLÉTER | Données | Dashboard |
| À COMPLÉTER | Analytics | Données |
| À COMPLÉTER | Dashboard | CI et scripts |
| À COMPLÉTER | CI, scripts, documentation | Analytics |

## 2. Question financière

Sur un an, Amazon et Alphabet ont-elles fait mieux que le S&P 500, et laquelle s'en écarte le plus ?

Public visé : étudiants et investisseurs débutants qui veulent comparer une action à son marché.

## 3. Instruments

| Rôle | Nom | Ticker Yahoo | Cotation |
|---|---|---|---|
| Indice | S&P 500 | `^GSPC` | États-Unis |
| Instrument A | Amazon | `AMZN` | NASDAQ |
| Instrument B | Alphabet, classe A | `GOOGL` | NASDAQ |

Les deux actions font partie du S&P 500, sont cotées en dollars et suivent le même calendrier de bourse. Ce sont deux grands groupes du numérique, présents notamment dans le cloud et la publicité.

## 4. Données

- Source : Yahoo Finance avec `yfinance`, sans identifiant. Bloomberg n'est pas utilisé.
- Période : un an par défaut, avec cinq ans d'historique disponibles, jusqu'à la dernière séance précédant le jour du lancement.
- Fréquence : journalière.
- Champ : cours de clôture ajusté des splits et des dividendes.
- Jours non cotés : absents des données, aucun cours n'est ajouté.
- Valeurs manquantes ou invalides : la date est supprimée pour les trois séries.
- Hors ligne : extrait enregistré, signalé comme données d'exemple.

## 5. KPI et dashboard

- Performance de chaque série sur la période.
- Écart de performance de chaque action avec l'indice, en points.
- Premier et dernier cours.
- Rendements journaliers, calculés et testés, non affichés.

Page unique, de haut en bas : titre et source, filtres, trois indicateurs, graphique, tableau, dates et unités.

Interactions : choix de la période (3 mois, 6 mois, 1 an, 3 ans, 5 ans) et du graphique (base 100 ou écart avec l'indice).

## 6. Backlog

À créer dans GitHub Issues, puis remplacer chaque titre par son lien.

| Issue | Critères d'acceptation | Développeur | Reviewer |
|---|---|---|---|
| Charger et nettoyer les trois séries | Dates communes, triées, sans doublon ; erreur claire si une série manque ; tests hors ligne | À COMPLÉTER | À COMPLÉTER |
| Comparer deux instruments à l'indice | Base 100 qui démarre à 100 ; rendements et écarts vérifiés par des tests | À COMPLÉTER | À COMPLÉTER |
| Afficher le dashboard | Trois courbes, KPI, choix de la période, message si les données manquent | À COMPLÉTER | À COMPLÉTER |
| Fournir un extrait hors ligne | Lancement sans internet, mention « DONNÉES D'EXEMPLE » visible | À COMPLÉTER | À COMPLÉTER |
| Mettre en place la CI | Ruff et pytest passent sous Python 3.12 à chaque PR | À COMPLÉTER | À COMPLÉTER |
| Documenter et vérifier un clone propre | Un membre installe et lance le projet avec le README seul | À COMPLÉTER | À COMPLÉTER |

## 7. Lancement et tests

Voir le [README](../README.md).

## 8. Risques et exclusions

- Yahoo Finance indisponible : bascule sur l'extrait enregistré.
- L'indice exclut les dividendes, les actions ajustées les intègrent : limite indiquée dans le dashboard.
- Exclus : temps réel, prévision, conseil d'investissement, déploiement en ligne, Bloomberg.
