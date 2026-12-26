---
name: markitdown_convert
description: Convert PDF/Word/Excel/PowerPoint/HTML files to Markdown with Microsoft MarkItDown installed locally, to save tokens when reading documents. Use when Abdelrhman sends a document or asks to convert a file to Markdown.
---

# MarkItDown Convert

- Tool: Microsoft MarkItDown, installed in ~/workspace/tools/markitdown/venv.
- Command: ~/workspace/tools/markitdown/venv/bin/markitdown <file> -o <output.md>
- Use for PDF, DOCX, XLSX, PPTX, HTML, CSV, JSON, XML, images (OCR/exif), audio transcription where supported.
- Convert first, then read the Markdown instead of the raw file to save tokens.
- Verify output exists and is non-empty before reporting success. Scanned PDFs may need OCR fallback.
