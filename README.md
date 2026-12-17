# PDF Lot Search

A small web app for finding which PDF, and which page, a serial or lot number appears in. Upload PDFs, type part of a number, and download just the matching page as its own PDF.

## Features

- **Live suggestions:** every 8–13 character number or code in the PDFs is indexed, and suggestions rank exact matches first, then numbers that start or end with what you typed (handy for searching by the last 4 digits).
- **Page-level results:** search reports the file and page number for each hit.
- **Single-page download:** pull one page out of a large PDF, with a custom file name.
- **File management:** upload and delete PDFs from the browser; the index rebuilds after each upload.

## How it works

```
browser ──► Express server (server.js) ──► pdf-parse    page-by-page full-text search
                    │                  └─► pdf-lib      extract a single page
                    └─► extract_numbers.py (pypdf) ──► search_index.json  number → files
```

## Run it

Needs Node.js 18+ and Python 3.

```bash
npm install
pip install -r requirements.txt
npm start            # http://localhost:3001
```

Or with Docker:

```bash
docker build -t pdf-lot-search .
docker run -p 3001:3001 pdf-lot-search
```

On Windows, double-click `start_app.bat`. Step-by-step instructions in Thai are in [README_WINDOWS.txt](README_WINDOWS.txt).

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/suggestions?q=` | Numbers matching a partial query |
| GET | `/api/search?term=` | Files and pages containing a term |
| GET | `/api/download?path=&page=&customName=` | Download one page as a PDF |
| GET | `/api/files` | List managed PDFs |
| POST | `/api/upload` | Upload a PDF (field `file`) and re-index |

## Stack

Node.js · Express · Multer · pdf-parse · pdf-lib · Python · pypdf · Docker
