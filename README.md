# Qui és més probable? / ¿Quién es más probable?

Joc de festa en català i castellà. Mode d'un sol mòbil i sala online.

## Activar la sala online (Firebase, pla gratuït)

1. A https://console.firebase.google.com crea un projecte (Google Analytics no cal).
2. **Build > Realtime Database > Create database**. Tria una regió europea i "locked mode".
3. A la pestanya **Rules**, enganxa tot el contingut de `database.rules.json` i prem **Publish**.
4. **Build > Authentication > Get started > Sign-in method > Anonymous > Enable**.
5. **Project settings > Your apps > Web (</>)**, registra l'app i copia l'objecte `firebaseConfig`.
6. A `config.js`, substitueix `null` per aquest objecte. Ha d'incloure `databaseURL`.

La `apiKey` web de Firebase es pot publicar: la protecció la donen les regles.

## Publicar a GitHub Pages

Settings > Pages > Deploy from a branch > `main` / `(root)`.
