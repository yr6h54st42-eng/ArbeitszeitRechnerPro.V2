# Arbeitszeitrechner Pro V2 als Windows-App bauen

Diese ZIP-Datei ist so vorbereitet, dass GitHub automatisch eine Windows-App daraus bauen kann.

## Enthaltene Dateien

- `index.html` - deine Arbeitszeitrechner-App
- `main.js` - startet die HTML-Datei in Electron
- `package.json` - App-Name, Build-Einstellungen und Abhängigkeiten
- `.github/workflows/build-windows.yml` - GitHub Actions Workflow für die Windows-EXE

## So gehst du auf GitHub vor

1. Erstelle auf GitHub ein neues Repository, zum Beispiel `Arbeitszeitrechner-Pro-V2`.
2. Lade den kompletten Inhalt dieses Ordners hoch, nicht nur einzelne Dateien.
3. Klicke auf **Commit changes**.
4. Öffne im Repository den Reiter **Actions**.
5. Wähle den Workflow **Build Windows App** aus.
6. Falls er nicht automatisch startet, klicke auf **Run workflow**.
7. Nach erfolgreichem Lauf findest du unten bei **Artifacts** die Datei **Arbeitszeitrechner-Pro-V2-Windows**.
8. Diese ZIP-Datei herunterladen und entpacken.
9. Darin findest du entweder den Installer oder die portable EXE.

## Lokal testen auf dem Mac

Wenn Node.js installiert ist:

```bash
npm install
npm start
```

## Windows-Datei lokal bauen

Am einfachsten auf einem Windows-PC:

```bash
npm install
npm run dist
```

Das Ergebnis liegt danach im Ordner `dist`.
