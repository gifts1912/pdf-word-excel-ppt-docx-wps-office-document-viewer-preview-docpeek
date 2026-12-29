# PDF, Word, Excel & PPT Viewer · DocPeek

Click a file in the DeepSeek Harness right sidebar and read it there. No office suite to install, no other window pops up.

To see the built-in sample first, click “+” in the right sidebar and pick the **DocPeek** card.

## What it opens

| Kind | Extensions |
|---|---|
| Word, Excel, PowerPoint | docx, doc, xlsx, xls, pptx, ppt |
| Legacy WPS Office | wps, et, dps |
| Apple Pages, Numbers, Keynote | pages, numbers, key |
| OpenDocument | odt, ods, odp |
| Other | pdf, rtf, csv |

- **Excel charts, pictures and conditional formatting are shown**, sheet by sheet.
- Text documents and slides are shown page by page, with selectable text, zoom and page navigation.
- Apple and WPS files can be **saved as Word, Excel or PowerPoint** in one click: the new file is placed next to the original, which is left untouched; existing files are never overwritten.
- Try 5 files for free, then pay ¥19.9 once for lifetime access. Built-in examples do not count.
- To go back to the built-in preview, pick it under "Open with" in the file header.
- After the first install, "Try the example" in the bottom-right corner shows built-in samples without any file of your own.

## How it works

DocPeek ships no document engine. It uses the LibreOffice Kit that comes with DeepSeek Harness to turn the file into pages on your computer, so the package is a few MB and your files never leave your machine.

## On Windows

The document engine of DeepSeek Harness needs the Microsoft Visual C++ runtime, which a freshly installed Windows may not have (the built-in Office preview needs it too). DocPeek then shows one button that downloads the official installer from Microsoft, checks its signature and runs it. PDF and CSV files open without it.

## Privacy

Files are converted and shown on your computer and are never uploaded. Like the other Yunfan plugins, DocPeek sends anonymous usage counts (event names only, no file names or contents) and fetches the list of recommended plugins; `DO_NOT_TRACK=1` turns both off.

## Known limits

- Preview only; no editing.
- The spreadsheet "Picture" view is an image: charts and formatting show, but cells cannot be selected; click "Data" in the toolbar to select and copy cell text. Very large sheets show the first 6000 rows and 60 columns.
- Apple documents are read by an open-source import library; complex layouts, effects and some charts may differ from the original app. When the engine cannot open a file, the first-page preview stored in the file is shown.
- Password-protected files cannot be opened (the page says so).
- Charts in Numbers files cannot be read; they are missing from the preview and from the converted Excel file.
- Layout can shift slightly after a format conversion; check the result.
- The document engine is available in local sessions only.

## Third-party components

pdf.js (Apache-2.0), fflate (MIT), Papa Parse (MIT). License texts are in `THIRD_PARTY_NOTICES.txt`. LibreOffice Kit (MPL-2.0) is provided by DeepSeek Harness and is not part of this package.
