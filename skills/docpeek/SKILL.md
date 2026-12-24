---
name: docpeek
description: Convert Apple Pages / Numbers / Keynote files (.pages .numbers .key) and legacy WPS Office files (.wps .et .dps) to Word, Excel or PowerPoint (.docx .xlsx .pptx) on this computer, inside DeepSeek Harness (Pages转Word、Numbers转Excel、Keynote转PPT、WPS转Word、苹果文稿打不开). Use it when the user asks to convert such a file, or when you need to read one and your own tools cannot open the format. The original is never changed. Previewing any Office, WPS, Apple, OpenDocument, RTF or PDF file needs no tool — the user clicks the file in the right sidebar.
---

# DocPeek

DocPeek is a DeepSeek Harness plugin. It has two parts:

1. **Preview (no model involved).** In the right sidebar the user clicks a file and DocPeek shows it: Word (.docx .doc), Excel (.xlsx .xls, with charts, pictures and conditional formatting), PowerPoint (.pptx .ppt), legacy WPS (.wps .et .dps), Apple Pages / Numbers / Keynote, OpenDocument (.odt .ods .odp), RTF, and — as an alternative viewer — PDF and CSV.
2. **Convert to Office formats.** Pages / Numbers / Keynote and legacy WPS files can be saved as .docx / .xlsx / .pptx next to the original.

Inside DeepSeek Harness the plugin registers this skill itself and fills in the real command line, including where the host's document engine is. The steps are:

```
node "<plugin>/bin/docpeek.cjs" convert "<file>" --kit "<LibreOffice Kit of this Harness>" --json
```

| Input | Output |
|---|---|
| .pages, .wps | .docx |
| .numbers, .et | .xlsx |
| .key, .dps | .pptx |

The answer is `{"ok":true,"source":"…","saved":"…"}`. The new file sits next to the original (`report.pages` → `report.docx`; if that name is taken, `report (2).docx`).

## Rules

- The original file is never modified, moved or deleted.
- Everything runs on this computer with the document engine that ships with DeepSeek Harness; nothing is uploaded.
- Layout can shift a little, as with any conversion between office suites. Say so and suggest the user check the result; do not promise an identical layout.
- Do not open Word, WPS, Pages or any other application to look at a file: that pops a window on the user's computer. To look at a document, the user clicks it in the right sidebar.
- DocPeek does not edit documents.
