# Book Tools

Book Tools is a single HTML file for two book production tasks. It exports the first and last pages of a PDF as JPEG images and generates print-ready ISBN-13 and EAN-13 barcodes. Both tools run offline in your browser. Your PDFs and barcode numbers stay on your device.

## Quick start

Download [book_tools.html](./book_tools.html) from this repository and open the saved file in a current desktop browser. Both tools are ready to use. The interface is in Czech, so the steps below use the button labels you will see on screen.

## Export the first and last PDF pages

1. Open **PDF do JPG**. Select **Vybrat PDF** (Choose PDF) or drag your file into the drop area. If the PDF is password-protected, enter its password and select **Odemknout** (Unlock).
2. Choose **300 DPI** for print, **150 DPI** for web use, or **96 DPI** for smaller files. The previews update when you change the resolution.
3. Select **Stáhnout JPG** under a preview to save that page, or **Stáhnout obě strany v ZIPu** to download both images in one ZIP archive.

For example, opening `book.pdf` produces `book_prvni-strana.jpg` (first page) and `book_posledni-strana.jpg` (last page). A single-page PDF produces one JPEG.

## Generate a barcode

1. Open **Generátor ISBN** and enter an ISBN-13 such as `978-80-53051-45-3`, or another EAN-13 number. Spaces and hyphens are accepted. If you enter the first 12 digits, the tool calculates the check digit. If a 13-digit entry has an incorrect check digit, you can review and apply the suggested correction.
2. Choose the print size and whether to show the ISBN above the bars. For PNG and TIFF, select **300**, **600**, or **1200 DPI**.
3. Download the format you need, or select **Tisk** (Print) and set the print scale to **100%** to preserve the barcode dimensions.

| Format | Output |
| --- | --- |
| SVG | Scalable vector artwork for a book cover or layout |
| PDF | A vector page sized to the barcode |
| PNG | A raster image at the selected resolution |
| TIFF | A 1-bit black-and-white image at the selected resolution |

## Project details

**Version** 1.0.0 · **Created** November 2026 · **Author** PB · [www.bartos.online](https://www.bartos.online/)

Book Tools uses Mozilla PDF.js for PDF rendering. Credits and license notices for bundled components are included in the HTML source.
