# 🏷️ Label Transformer

Wandelt A4-Versandetiketten von **eBay.de** (Deutsche Post Brief/Warensendung, Hermes, DHL) in druckfertige Etiketten für **Etikettendrucker** um. Die Etiketten werden passend zugeschnitten, in der richtigen Reihenfolge sortiert und als **ein einziges PDF** ausgegeben.

Alles läuft lokal im Browser. Es werden keine Daten hochgeladen.

## Features

* **Etikett-Typen:** Briefe / Warensendung (Internetmarke), Hermes, DHL (Online-Frankierung)
* **Zielformate:** 4×6" (100×150 mm) und 89×36 mm (nur Briefe)
* **Ohne Schnittmarken:** Es wird nur der eigentliche Etikettinhalt ausgeschnitten.
* **Richtige Reihenfolge:** Sortierung nach Download-Zeitpunkt oder Dateiname, unabhängig davon, wie Windows die Dateien übergibt
* **Sammel-PDF:** alle Etiketten als ein Druckauftrag, eine Seite pro Etikett. Zusätzlich gibt es einen ZIP-Download mit Einzeldateien.
* **Mehrseitige PDFs:** Jede Seite wird zu einem eigenen Etikett.
* **Vorschau** aller Etiketten vor dem Drucken
* Drag \& Drop, keine Installation, kein Server

## Setup

1. `label-transformer.html` herunterladen
2. Per Doppelklick im Browser öffnen (Chrome, Edge oder Firefox)

Fertig. Eine Internetverbindung wird nur gebraucht, um die Bibliotheken ([pdf-lib](https://pdf-lib.js.org/), [pdf.js](https://mozilla.github.io/pdf.js/), [JSZip](https://stuk.github.io/jszip/)) und die Schriften per CDN zu laden.

## Benutzung

1. **Einstellungen wählen:** Etikett-Typ, Zielformat und Reihenfolge (Standard: Download-Zeitpunkt, älteste zuerst)
2. **PDFs** in das Ablagefeld ziehen oder über „Dateien auswählen“ hinzufügen
3. **Vorschau prüfen**
4. **„Alle als ein PDF“** herunterladen und drucken

### Druckeinstellungen

|Einstellung|Wert|
|-|-|
|Skalierung|**Tatsächliche Größe / 100 %** (nicht „An Seite anpassen“)|
|Papierformat|passend zur Etikettenrolle, z. B. 4×6" / 100×150 mm|
|Ausrichtung|Automatisch Hoch-/Querformat|

Tipp: Druck immer das Sammel-PDF und nicht mehrere Einzel-PDFs aus dem Explorer. Windows schickt mehrere Dateien parallel an den Drucker, dann stimmt die Reihenfolge nicht mehr.

## Hinweise

* **DHL:** Die Paketmarke (ca. 19 × 10 cm) wird auf 4×6 auf etwa 75 % verkleinert. Prüf beim ersten Mal, ob sich die Barcodes scannen lassen, zum Beispiel mit der Post \& DHL App.
* **Zuschnitt:** Die Positionen sind auf die aktuellen A4-Layouts von eBay.de abgestimmt. Ändert eBay oder der Versanddienstleister das Layout, müssen die Koordinaten im Code angepasst werden (Suche nach `box = {`).
* **Hermes mit 89×36** ist nicht kalibriert.

## Lizenz

MIT

