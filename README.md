**English** | 

# 🏷️ Label Transformer

Turns A4 shipping labels from **eBay.de** and **Deutsche Post** (letters / Warensendung, Hermes, DHL) into print-ready labels for thermal label printers: cropped, sorted in the right order, and merged into a single PDF. Everything runs locally in your browser. No data is uploaded.

## Setup

Download `label-transformer.html` and open it in your browser. That's it.

## Usage

1. Choose the label type, target format and sort order
2. Drag & drop your PDFs
3. Click **"Alle drucken"** (print all) or **"Alle in einer PDF"** (download as one PDF)

**Print settings:** scale **100 % / actual size**, paper size matching your label roll, orientation **landscape**.

## Formats

| Format | Letters | DHL | Hermes |
|---|:-:|:-:|:-:|
| 4×6" (100×150 mm) | ✓ | ✓ | ✓ |
| 100×200 mm | | ✓ | |
| 101×54 mm, 89×36 mm, 62×29 mm | ✓ | | |
| Custom size | ✓ | ✓ | |

## Notes

- DHL labels are scaled down to about 75 % on 4×6. Do a test scan of the barcodes once.
- Cropping is calibrated to the current eBay.de and Deutsche Post layouts.

## License

MIT
