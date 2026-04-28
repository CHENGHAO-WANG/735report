# 735 Report

NeurIPS 2025-style course report scaffold.

## Build

Compile the report with the verified MiKTeX fallback:

```powershell
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

If Perl is installed for MiKTeX, `latexmk` can also run the full build:

```powershell
latexmk -pdf main.tex
```

The report should stay within the assigned 9-page limit.
