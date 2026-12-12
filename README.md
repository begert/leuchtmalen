# Leuchtmalen

Mal-App für Kinder: leuchtende Neonlinien mit dem Finger auf schwarzem Grund.
Läuft im Browser, auch auf alten iPads mit iOS 12, und funktioniert nach dem ersten Öffnen offline.

## Funktionen
- Malen mit mehreren Fingern gleichzeitig
- 8 Leuchtfarben und Regenbogenfarbe
- 3 Pinselgrössen
- Spiegelmodus (2- oder 4-fach, wie ein Kaleidoskop)
- Zurück (bis 8 Schritte), Löschen (2× tippen), Bild speichern

## Dateien
- `index.html` – die ganze App
- `sw.js` – Offline-Modus (Service Worker)
- `apple-touch-icon.png` – Symbol für den Home-Bildschirm

## Veröffentlichen mit GitHub Pages
1. Die drei Dateien ins Repo (Hauptordner) hochladen.
2. Repo → Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save.
3. Nach 1–2 Minuten ist die App unter `https://<benutzername>.github.io/<repo>/` erreichbar.

## Auf dem iPad installieren
1. Die Adresse in Safari öffnen.
2. Teilen-Symbol → „Zum Home-Bildschirm“.
3. Die App einmal mit Internet öffnen, danach geht sie auch offline.

## Änderungen
Nach einer Änderung in `sw.js` die Zeile `var CACHE = 'leuchtmalen-v1';` hochzählen (v2, v3 …),
damit das iPad die neue Version holt. Eventuell die App zweimal öffnen.
