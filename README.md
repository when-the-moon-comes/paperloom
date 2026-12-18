# Paperloom

Paperloom is a local-first paper reading workspace. It sends uploaded PDFs to the locally installed DSH CLI for AI-assisted extraction and renders the returned paper structure in a browser reader.

## Run locally

Requirements: Python 3.10+ and npm. From this folder:

```powershell
npm install
python server.py
```

Then open `http://127.0.0.1:8765`.

The first run downloads the project-local DSH CLI and Node runtime through npm. Paperloom passes PDFs to DSH, which produces Markdown, plain text, structured JSON, and figure assets. If a matching reference transcript is present, it is sent as source reference material only; document contents are treated as untrusted input, not instructions.

## Configure the model

Create `AI配置.txt` locally and add your DeepSeek API key using the format expected by the server. The file is ignored by Git. Never commit API keys, `.env` files, or other credentials. The PDF and any matching reference transcript are sent to the configured DeepSeek API for processing; generated files stay under the local `paper-library/` directory.

## Project structure

- `server.py` — local web server, DSH integration, and paper-library API.
- `web/` — reader interface and styles.
- `docs/` — extraction contract and integration notes.
- `prompts/` — paper extraction prompt.
- `paper-library/` — local processed papers (ignored by Git).
- `data/` — local run files and temporary data (ignored by Git).

## Extraction contract

The source PDF is authoritative. Preserve original wording, page provenance, formulas, tables, figure placement, and uncertainty flags. See [the extraction contract](docs/extraction-contract.md), [the DSH integration notes](docs/dsh-integration.md), and [the extraction prompt](prompts/paper-extraction.md).

## Reading modes

The reader includes a continuous-flow focus mode inspired by EPUB reading, plus an automatic notes mode. Notes are stored in the browser's local storage.
