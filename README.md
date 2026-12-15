# Båt ⚓

Application web progressive (PWA) pour apprendre le vocabulaire d'un voilier en bois, en anglais, norvégien et français.
Sans backend, sans dépendance : HTML + CSS + JavaScript. Fonctionne hors ligne, installable sur iPhone.

- Schéma interactif d'une goélette : on touche une pièce pour voir son nom, sa prononciation, l'audio et une illustration.
- 44 mots (coque, mâts et gréement, voiles, pont, directions), à modifier dans `bateau.json`.
- Quiz : toucher la bonne pièce sur le schéma.
- Photo du bateau, gardée uniquement sur l'appareil.

## Lancer en local

```bash
python3 -m http.server 8000   # puis http://localhost:8000
```

Avant de publier : `npm run build` régénère la liste de fichiers hors ligne (`sw.js`).
