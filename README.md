# KATTOO GitHub Package

## Dateien
- `index.html` – Hauptseite
- `galerie.html` – filterbare Endless-Galerie
- `assets/` – Bilder, Logo und Hintergrund

## Bildbenennung
Vier übergeordnete Stile:
- `C1.webp`, `C2.webp`, ... = Color
- `SW1.webp`, `SW2.webp`, ... = Schwarzweiß
- `LA1.webp`, `LA2.webp`, ... = Lineart
- `CU1.webp`, `CU2.webp`, ... = Cover-up / Rework

Unterstützte Formate: `.webp`, `.jpg`, `.jpeg`, `.png`. WebP wird zuerst geprüft.

Die Galerie sucht aktuell je Kategorie nach Nummern 1–60. Die Obergrenze steht in `galerie.html` im Objekt `categories` und kann bei Bedarf erhöht werden. Fehlende Nummern werden automatisch übersprungen.

## Austauschbarkeit
Ein Bild wird ersetzt, indem die Datei mit exakt demselben Namen überschrieben wird. Beispiel: `SW7.webp`. Dadurch bleiben Filter und Positionierung ohne Codeänderung erhalten.


## Artist-Portrait

Das freigestellte Hero-Portrait liegt unter:

`assets/kattoo-artist.webp`

Ein späterer Austausch ist ohne Codeänderung möglich: neue Datei auf denselben Namen bringen und ersetzen. Transparente WebP- oder PNG-Dateien funktionieren am besten.
