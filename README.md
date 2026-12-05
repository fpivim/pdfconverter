# PDF to Excel Converter (GitHub Pages)

A static browser-based PDF text extractor that exports an XLSX workbook.

## Deploy to GitHub Pages
1. Create a new public GitHub repository, for example `pdf-to-excel`.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the URL shown there.

## Large PDF notes
- The PDF is processed locally in the visitor's browser; it is not uploaded to GitHub or another server.
- There is no 100MB upload limit imposed by GitHub Pages for the visitor's local PDF selection.
- 100MB+ PDFs may still fail if the browser/device does not have enough available memory. A modern desktop browser is recommended.
- Scanned/image-only PDFs need OCR. This starter version extracts selectable PDF text and table-like positioning; it does not perform OCR.
- PDF-to-Excel layout reconstruction is approximate. Complex merged cells, multi-column layouts, and irregular tables may need manual cleanup.
- PDF.js and SheetJS are loaded from public CDNs, so an internet connection is required when opening the site.

## Files
- `index.html`: complete website.
