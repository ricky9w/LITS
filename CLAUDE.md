# CLAUDE.md

## Project Overview

**LITS (Leave It to Scripts)** is a collection of standalone utility scripts that automate repetitive tasks. Each script lives in its own directory with its own README. The project is MIT-licensed, authored by Richard Wang.

## Repository Structure

```
LITS/
├── CLAUDE.md                            # This file
├── LICENSE                              # MIT License
├── README.md                            # Project overview
├── batch-ppt-to-pdf/
│   ├── README.md                        # Usage docs
│   └── batch_ppt_to_pdf.py             # Python: batch convert PPT/PPTX to PDF (Windows-only)
└── teaching-applysquare/
    ├── README.md                        # Usage docs (Chinese)
    └── teaching-applysquare.js          # Tampermonkey userscript for course material downloads
```

## Scripts

### batch-ppt-to-pdf (Python)
- **Purpose**: Batch convert `.ppt`/`.pptx` files to PDF using PowerPoint COM automation
- **Platform**: Windows only (requires Microsoft PowerPoint installed)
- **Dependencies**: `win32com.client`, `comtypes.client` (Windows COM libraries)
- **Run**: `python batch_ppt_to_pdf.py` (converts all PPT files in the current directory)
- **Config**: Set `BITS = 32` or `BITS = 64` at the top of the script to match your PowerPoint installation

### teaching-applysquare (JavaScript)
- **Purpose**: Tampermonkey userscript that adds download links on teaching.applysquare.com course pages
- **Platform**: Browser with Tampermonkey extension
- **Dependencies**: jQuery (assumed available on the target page)
- **Install**: Add the script via Tampermonkey

## Development Notes

- **No build system** — scripts are standalone and run directly
- **No package manager** — no `package.json`, `requirements.txt`, or similar
- **No automated tests** — manual testing only
- **No CI/CD** — no GitHub Actions or other pipelines
- **No linter/formatter config** — no `.eslintrc`, `.pylintrc`, or similar

## Code Conventions

- **Python**: Procedural style, `if __name__ == "__main__"` entry point, module-level constants for configuration
- **JavaScript**: IIFE pattern for isolation, event-driven (onload/onhashchange), mix of vanilla JS and jQuery
- Scripts are small and self-contained (under 60 lines each)
- Each script directory has its own `README.md` with usage instructions

## Git

- **Primary branch**: `master`
- Commit messages are short and descriptive in English
