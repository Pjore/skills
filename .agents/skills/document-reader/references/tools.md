# Local tools

Choose the smallest available tool that covers the evidence; check support and fidelity for the actual file.

| Tool | Useful for | Limitation |
|---|---|---|
| Python `zipfile` + XML | Native PPTX/Office relationships, notes, comments and chart data | Requires explicit mapping and interpretation |
| [python-pptx](https://python-pptx.readthedocs.io/) | PPTX shapes, tables, charts, images and speaker notes | Supplement unsupported comment structures with XML; not a slide renderer |
| [MarkItDown](https://github.com/microsoft/markitdown) or [pptx2md](https://github.com/ssine/pptx2md) | Convenient PPTX-to-Markdown extraction | Verify comments, images and diagram fidelity separately |
| [Poppler](https://poppler.freedesktop.org/) / [Tesseract](https://github.com/tesseract-ocr/tesseract) | PDF text or selected-page rendering / local OCR | OCR and PDF extraction do not recover omitted PPTX metadata |
| [Apache POI](https://poi.apache.org/components/slideshow/xslf-cookbook.html) | Java-based PPTX access and selected-slide PNG rendering | Check visual fidelity and fonts |
| [Docling](https://docling-project.github.io/docling/usage/supported_formats/) | Rich multi-format parsing, including Keynote with its iWork extra | May require substantial dependencies or models; validate metadata coverage |
| [python-docx](https://python-docx.readthedocs.io/) / [openpyxl](https://openpyxl.readthedocs.io/) | Word / spreadsheet structure | Validate support for comments and revisions; openpyxl does not calculate formulas |

When installed, examples for local PDF/image work are `pdftotext -layout input.pdf output.txt`, `pdftoppm -f 1 -l 1 -png -singlefile input.pdf page1`, and `tesseract crop.png stdout`. Use a workspace for outputs.

Prefer local, read-only processing. Install only when permitted and necessary, preferably in an isolated environment; do not install a full office suite by default. LibreOffice remains a rendering fallback. Do not send sensitive or confidential content to remote captioning or OCR services.
