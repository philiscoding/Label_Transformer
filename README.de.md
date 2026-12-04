[English](README.md) | **Deutsch**

# 🏷️ Label Transformer

Wandelt A4-Versandetiketten von **eBay.de** und der **Deutschen Post** (Briefe / Warensendung, Hermes, DHL) in druckfertige Etiketten für Etikettendrucker um: richtig zugeschnitten, richtig sortiert, als ein einziges PDF. Alles läuft lokal im Browser, es werden keine Daten hochgeladen.

## Setup

`label-transformer.html` herunterladen und im Browser öffnen. Fertig.

## Benutzung

1. Zielformat und Reihenfolge wählen. Der Etikett-Typ (Brief, DHL, Hermes) wird automatisch erkannt, gemischte Stapel gehen in einem Rutsch
2. PDFs ins Ablagefeld ziehen
3. **„Alle drucken“** oder **„Alle in einer PDF“** klicken

**Druckeinstellungen:** Skalierung **100 % / Tatsächliche Größe**, Papierformat passend zur Etikettenrolle, Ausrichtung **Querformat**.

## Formate

| Format | Briefe | DHL | Hermes |
|---|:-:|:-:|:-:|
| 4×6" (100×150 mm) | ✓ | ✓ | ✓ |
| 100×200 mm | | ✓ | |
| 101×54 mm, 89×36 mm, 62×29 mm | ✓ | | |
| Eigenes Format | ✓ | ✓ | ✓ |

## Features

- **Automatische Etikett-Erkennung:** Jede Seite wird anhand ihres Textes erkannt (z. B. Frankier-ID der Internetmarke, „DHL Online Frankierung“, „Hermes“). Briefe, DHL- und Hermes-Etiketten lassen sich so gemischt in einem Rutsch verarbeiten. Nicht erkannte Seiten werden als Brief verarbeitet und in der Vorschau markiert. Der Typ lässt sich weiterhin manuell wählen.
- Sprachen: Deutsch, Englisch, Französisch, Spanisch, Italienisch, Niederländisch, Polnisch
- Dunkelmodus (Standard) und Hellmodus
- Mehrseitige PDFs: Jede Seite wird zu einem eigenen Etikett
- Komplett offline: eine einzige HTML-Datei, die keinerlei Netzwerkverbindungen aufbaut

## Hinweise

- DHL-Paketmarken werden auf 4×6 auf ca. 75 % verkleinert. Barcodes einmal testweise scannen.
- Der Zuschnitt ist auf die aktuellen Layouts von eBay.de und der Deutschen Post abgestimmt.

## Lizenz

MIT. Eingebundene Fremdbibliotheken: [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT), [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0), [JSZip](https://github.com/Stuk/jszip) (MIT), Schriften Inter Tight und JetBrains Mono (SIL OFL 1.1).

Kein offizielles Produkt von eBay, Deutsche Post, DHL oder Hermes.
