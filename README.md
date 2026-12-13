# Aquarium (Riff + Fluss) für den Fire TV Stick

Zwei selbstlaufende Aquarien als Webseite: **Riff** (Meer) und **Fluss** (Süßwasser). Keine Steuerung, kein Futter, kein Szenenwechsel.
Die Fische sind aus Fotos gebaute 3D-Modelle, vorgerendert als Sprite-Sheets (`*_sheet.webp`). Hintergrund, Wasserbewegung und Licht laufen live im Browser (WebGL), der Ton wird synthetisch erzeugt (Meeresrauschen im Riff, Bachlauf im Fluss).

## Aufbau
- `index.html`: Startseite mit zwei Kacheln (Riff, Fluss). Unten rechts steht die **Versionsnummer**.
- `riff/` und `fluss/`: je eine eigene Seite (`index.html`) mit Ordner `fish/` (Hintergrund, Sprite-Sheets, `meta.js`, `riff.js` bzw. `bild.js` = eingebettetes Hintergrundbild).
- `.nojekyll`: sorgt dafür, dass GitHub die Dateien unverändert ausliefert.
- Gesamtgröße ca. 5 MB.

## Auf GitHub Pages veröffentlichen
1. Auf github.com ein neues **öffentliches** Repository anlegen (z. B. `aquarium`).
2. "Add file" -> "Upload files": den **Inhalt dieses Ordners** hochladen (`index.html`, `.nojekyll`, Ordner `riff` und `fluss`, dabei jeweils mit allen Dateien in `fish`), committen.
3. Repository -> Settings -> Pages -> Source: "Deploy from a branch", Branch `main`, Ordner `/ (root)` -> Save.
4. Nach 1-2 Minuten erreichbar unter `https://<dein-name>.github.io/aquarium/`
   (direkt: `.../riff/` und `.../fluss/`).
5. Nach einem Update ebenso hochladen und die **Versionsnummer** unten rechts auf der Startseite prüfen: Stimmt sie, ist die neue Fassung angekommen. Zeigt sie noch die alte, liefert der Browser den Cache aus (Seite neu laden bzw. im Silk-Browser den Cache leeren).

## Auf dem Fire TV Stick
1. Silk-Browser öffnen, Adresse eingeben, als Lesezeichen/Startseite speichern.
2. Auf der Startseite mit den Pfeiltasten Riff oder Fluss wählen, **OK** drücken.
3. In der Szene einmal **OK** drücken: schaltet Vollbild und Ton ein (Browser erlauben das nur nach einer Eingabe). Danach schaltet OK nur noch den Ton um.
4. Bildschirmschoner ausschalten: Einstellungen -> Display & Töne -> Bildschirmschoner.
5. Die Szene lädt sich alle 6 Stunden selbst neu; danach OK erneut drücken (Vollbild/Ton).

## Leistung
Die Szene wird höchstens in 1280 Pixeln Breite berechnet und aufs Bild hochskaliert. Fällt die Bildrate unter 24 fps, schaltet die Seite selbst schrittweise auf geringere Auflösung und zuletzt auf 19 fps herunter (nie wieder zurück, damit nichts flackert).

## Einstellungen (in `riff/index.html` bzw. `fluss/index.html`)
- Wassergeschwindigkeit: `drawBg(T * 0.5)`; Stärke der Verzerrung: `q=uv+(q-uv)*…`; Lichtgeschwindigkeit: `float tl=uT*.4`.
- Fische pro Art: Liste `CAST` (`groups` = Gruppen, `n` = Tiere pro Gruppe).
- Qualitätsstufen: `QUAL`.

## Versionen
Bei jeder Änderung die Zahl in `index.html` (`<div id="ver">`) um eins erhöhen.
- v2: Fluss-Szene neu, Verstecken entfernt, Qualitätsregelung, Bachlauf-Ton, ruhigeres Wasser/Licht.
- v3: Riff: Feenbarsch, Grundel und Kardinalbarsch entfernt (weniger Fische für den Fire TV Stick).

## Quellen
- Fisch-Texturen: Wikimedia Commons (Lizenzen siehe `c:\_Repos\fisch\ref\QUELLEN.txt`; mehrere CC BY 2.5 mit Namensnennung: Williams, Carpenter, Van Tassell et al., PLoS ONE 2010). Wenn die Seite öffentlich ist, die Namensnennung dort aufführen (z. B. in der README des Repositorys).
- Riff- und Fluss-Hintergrund: KI-Bilder aus deinem bestehenden Artifact.
