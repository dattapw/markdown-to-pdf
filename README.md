This is a simple pandoc and weasyprint setup to convert my markdown files to PDFs. I'm on a mac so homebrew simplifies the installation a lot.

# Getting started

## Install Pandoc and weasyprint

```bash
brew install pandoc weasyprint
```

## Convert markdown to PDF

```bash
pandoc input.md \
    -o output.pdf \
    --pdf-engine=weasyprint \
    --css pandoc-weasy.css
```
