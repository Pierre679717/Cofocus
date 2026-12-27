# CoFocus — Note de passation

> Ce fichier dit où en est le projet. Mets-le à jour à la fin de chaque séance (2 minutes).

## Où j'en suis

- **Semaine :** S01 — carte 1 faite, carte 2 (`ng new`) en cours
- **Épic :** A — Les fondations
- **Dernier tag poussé :** aucun
- **Prochain jalon :** `v0.1-layout` (fin S05) — la coquille du site navigue
- **Repo :** github.com/Pierre679717/Cofocus — public, branche `main`, cloné dans `~/Cofocus` (HTTPS)

## État de la semaine 01 (réduite à 2 séances)

| Carte | État |
|---|---|
| 1 · Remettre le repo d'aplomb | ✅ Poussé — `c0228bb` |
| 2 · Générer le projet Angular (`ng new`) | 🔄 En cours |

## Environnement

- Node.js 24.22.2 (LTS) · npm 11.19.1 · Angular CLI 22.2.5 · Git 2.43.0
- WSL2 Ubuntu, linux x64

## Rythme

- 2 séances d'1 h par semaine : mercredi et samedi
- Priorité 🔴 Maintenant : S01 → S18 (jusqu'au jalon C)

## Prochaine étape

Générer le projet Angular :
`ng new cofocus --directory . --skip-git --style=scss --ssr=false`
puis `ng serve`, vérifier le `.gitignore`, commit `chore: scaffold angular project`.

## Points bloquants

- Planning écrit pour Angular 18, je travaille en Angular 22 : fichiers `app.ts` / `app.html`
  sans suffixe `.component`, tests Vitest au lieu de Jasmine. Cartes concernées : S02·1, S08, S11.
- Les 3 premiers commits ne suivent pas Conventional Commits : on ne réécrit pas l'historique
  (repo public). Le format s'applique à partir de `c0228bb`.

## Décisions prises

- Angular 22 moderne : standalone, signals, `input()`/`output()`, `@if`/`@for`, Vitest.
- Le README « cible » est devenu `docs/VISION.md` ; le README public reste honnête.
- On répare le repo existant au lieu de le recréer.
- Planning en semaines numérotées, sans dates.