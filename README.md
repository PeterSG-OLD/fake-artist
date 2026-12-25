# Fake Artist — Browser-Multiplayer Partyspiel

Ein leichtgewichtiges Single-File-Partyspiel (HTML/CSS/JS, ohne Build-Step) für **Lokal (Pass-and-Play)** und **Online-Multiplayer** via Firebase Realtime Database.

## Features
- **Lokal / Pass-and-Play** (sofort ohne Setup spielbar) & **Online-Multiplayer** mit Raum-Code
- **Kategorien & geheime Begriffe** (Tiere, Essen, Orte, Filme & Serien, Alltag, Berufe)
- **Zug-Timer** pro Strich, **Web-Audio-Sounds** und **Live-Emoji-Reaktionen**
- **Mobile-optimiert:** `touch-action: none` auf dem Canvas und Zoom-Schutz im Viewport

## 1. Firebase Realtime Database Setup (für Online-Modus)
1. Öffne die [Firebase Console](https://console.firebase.google.com/) und erstelle ein neues Projekt (Google Analytics kann aus bleiben).
2. Gehe zu **Build → Realtime Database → Datenbank erstellen** (Standort z. B. `europe-west1`) und starte zunächst im **Testmodus**.
3. Öffne in der Realtime Database den Tab **Regeln (Rules)**, füge den Inhalt aus [`firebase.rules.json`](firebase.rules.json) ein und klicke auf **Veröffentlichen**.
4. Gehe zu **Projekteinstellungen → Deine Apps → Web (`</>`)**, registriere eine Web-App und kopiere das `firebaseConfig`-Objekt.
5. Trage die Werte ganz oben im `<script>`-Block von [`index.html`](index.html) bei `const firebaseConfig = { ... }` ein (ersetze `YOUR_API_KEY`, `YOUR_DATABASE_URL`, etc.).

> Ohne eingetragene `firebaseConfig` zeigt der Online-Modus automatisch einen Hinweis an; der **Lokal / Pass-and-Play**-Modus funktioniert immer sofort.

## 2. Deployment

### GitHub Pages
1. Repository auf GitHub öffnen → **Settings → Pages**.
2. Unter **Build and deployment** → Source: **Deploy from a branch**.
3. Branch **`main`** und Ordner **`/ (root)`** wählen → **Save**.
4. Nach ca. 1 Minute ist das Spiel unter `https://<username>.github.io/<repo>/` erreichbar.

### Netlify Drop
1. Öffne [app.netlify.com/drop](https://app.netlify.com/drop).
2. Ziehe den Projektordner (mit `index.html`) per Drag & Drop ins Browserfenster.
3. Sofort über die generierte `*.netlify.app`-URL spielbar.

## 3. Lokal testen
- **Ohne Server:** `index.html` direkt im Browser öffnen (für Lokal-Modus) oder `python3 -m http.server 8080` starten.
- **Multiplayer testen:** Öffne die URL in **2 Browser-Tabs** (oder parallel auf **Handy + PC**), erstelle im ersten Tab einen Raum und tritt im zweiten Tab mit dem Raum-Code bei.
