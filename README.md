# Maîtriser l'Intégration Continue avec GitHub Actions

## Objectif
Exécuter automatiquement les tests à chaque push et Pull Request vers `main`.

## Fichiers
| Fichier | Rôle |
|---|---|
| `index.js` | Fonctions `add` et `multiply` |
| `index.test.js` | Tests |
| `.github/workflows/ci.yml` | Pipeline CI |

## Étapes du pipeline
1. Récupération du code.
2. Installation de Node.js 24 avec cache npm.
3. Installation des dépendances.
4. Exécution des tests.

## Lancer en local
```bash
npm install
npm test
```
