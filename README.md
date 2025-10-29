
# Bilderrahmen Galerie – GitHub Pages

Statische Galerie mit Hotspots und rechtem Panel (Bände, Preise, Daten), plus Gesamtsumme-Button.

## Inhalte
- `index.html` – fertige, eingebettete App (kein Build/Server nötig)
- `frames.json` – Datenquelle (zur Referenz; Index nutzt eine eingebettete Kopie)
- `assets/Vorlage.jpeg` – Hintergrundbild der Wand
- `.nojekyll` – deaktiviert Jekyll auf GitHub Pages

## Deploy (GitHub Pages)
1. Neues Repo erstellen (z. B. `manga-wall`).
2. Dateien aus diesem Ordner ins Repo legen/committen.
3. Push nach GitHub (`main` oder `master`).
4. Repository → **Settings** → **Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (root)
5. Die Seite wird unter `https://<username>.github.io/<repo>/` erreichbar.

## Lokal testen
Einfach `index.html` im Browser öffnen.
(Alles ist eingebettet; kein Server notwendig.)

## Daten aktualisieren
- `frames.json` anpassen (Serien, Preise, Daten).
- Für eine Version, die `frames.json` zur Laufzeit lädt (statt eingebettet), stelle ich bei Bedarf eine `fetch()`-Variante bereit.
