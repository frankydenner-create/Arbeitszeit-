# Arbeitszeit als App (PWA)

Inhalt dieses Pakets:

- `index.html` – die App
- `manifest.webmanifest` – Name, Farben und Icons der App
- `sw.js` – Offline-Funktion
- `icons/` – App-Symbole

## 1. Veröffentlichen (einmalig)

Eine PWA muss über **https** erreichbar sein. Dafür brauchst du einen Webspace. Zwei kostenlose Wege:

**Netlify (am einfachsten)**
1. Auf app.netlify.com ein Konto anlegen.
2. Im Bereich „Sites“ den **entpackten Ordner** (nicht die ZIP-Datei) in das Feld „Drag and drop your site folder here“ ziehen.
3. Netlify zeigt dir eine Adresse wie `https://dein-name.netlify.app`.

**GitHub Pages**
1. Ein neues Repository anlegen und alle Dateien hochladen (Ordner `icons` mit).
2. Unter „Settings → Pages“ den Branch `main` und den Ordner `/ (root)` auswählen.
3. Die Adresse lautet `https://dein-name.github.io/repository-name/`.

## 2. Auf dem Handy installieren

- **iPhone (Safari):** Adresse öffnen, Teilen-Symbol, „Zum Home-Bildschirm“.
- **Android (Chrome):** Adresse öffnen, Menü (drei Punkte), „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

Danach startet die App wie jede andere App im Vollbild und funktioniert auch ohne Internet.

## Gut zu wissen

- **Daten:** Alle Einträge werden nur auf dem Gerät gespeichert, in dem Browser, mit dem du die App installiert hast. Es gibt keine Synchronisierung zwischen Geräten. Die Einträge aus der Claude-Version der Seite werden nicht übernommen, die App startet leer.
- **Datenverlust vermeiden:** Wenn du die Browserdaten löschst oder die App entfernst, sind die Einträge weg. Speichere deshalb regelmäßig eine Sicherung (ganz unten: „Sicherung speichern“). Mit „Sicherung laden“ stellst du die Einträge auf demselben oder einem neuen Gerät wieder her. Die CSV-Datei der Monatsübersicht ist nur für Auswertungen gedacht und lässt sich nicht zurückladen.
- **Schriftart offline:** Die Schriftart wird beim ersten Start aus dem Internet geladen. Ohne Internet nutzt die App eine Systemschrift. Die Funktion ist dieselbe.
- **Automatischer Start und Erinnerungen:** Die App läuft nicht im Hintergrund. Der automatische Start greift, sobald du die App nach der Startzeit öffnest. Für eine Erinnerung am Handy nutze zusätzlich einen Wecker.
- **Updates:** Wenn du die Dateien später austauschst, erhöhe in `sw.js` die Zahl bei `VERSION` (z. B. `arbeitszeit-v2`), damit die Handys die neue Version laden.
- **Monatsbericht als PDF:** In der Monatsübersicht speichert „Monatsbericht als PDF speichern“ eine fertige PDF-Datei. Dafür braucht die App einmal Internet, weil der PDF-Baustein von einem externen Server geladen wird.
- **Monatsbericht drucken:** In der Monatsübersicht kannst du optional deinen Namen eintragen und mit „Monatsbericht drucken“ eine druckbare Fassung mit Tabelle und Summe öffnen. Dort lässt sich auch „Als PDF speichern“ wählen.
