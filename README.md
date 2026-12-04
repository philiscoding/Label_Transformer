**English** | [Deutsch](README.de.md)

# 🏷️ Label Transformer

Turns A4 shipping labels from **eBay.de** and **Deutsche Post** (letters / merchandise, Hermes, DHL) into print-ready labels for thermal label printers: cropped, sorted in the right order, and merged into a single PDF. Everything runs locally in your browser. No data is uploaded.

## Setup

Download `label-transformer.html` and open it in your browser. That's it.

## Usage

1. Choose the target format and sort order. The label type is detected automatically (letter, DHL, Hermes), so mixed batches work in one go
2. Drag & drop your PDFs
3. Click **Print all**, or download everything with **All in one PDF**

**Print settings:** scale **100 % / actual size**, paper size matching your label roll, orientation **landscape**.

## Formats

| Format | Letters | DHL | Hermes |
|---|:-:|:-:|:-:|
| 4×6" (100×150 mm) | ✓ | ✓ | ✓ |
| 100×200 mm | | ✓ | |
| 101×54 mm, 89×36 mm, 62×29 mm | ✓ | | |
| Custom size | ✓ | ✓ | ✓ |

## Features

- **Automatic label detection:** each page is identified by its text (e.g. the Internetmarke franking ID, “DHL Online Frankierung”, “Hermes”), so letters, DHL and Hermes labels can be mixed in one batch. Unrecognized pages are processed as letters and flagged in the preview. You can still pick the type manually.
- Languages: English, German, French, Spanish, Italian, Dutch, Polish
- Dark mode (default) and light mode
- Multi-page PDFs: each page becomes its own label
- Works fully offline: a single self-contained HTML file that makes no network requests

## Notes

- DHL labels are scaled down to about 75 % on 4×6. Do a test scan of the barcodes once.
- Cropping is calibrated to the current eBay.de and Deutsche Post layouts.

## License

MIT. Bundled third-party code: [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT), [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0), [JSZip](https://github.com/Stuk/jszip) (MIT), fonts Inter Tight and JetBrains Mono (SIL OFL 1.1).

Not affiliated with eBay, Deutsche Post, DHL or Hermes.
