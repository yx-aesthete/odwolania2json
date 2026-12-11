# Odwołania2json

Configurable extractor that turns Polish public-procurement appeal documents (appeal, power of attorney, fee transfer) into structured JSON, with a source quote behind every value.

Built at HackNation 2026 (Bydgoszcz, 21–22 November 2026) for the challenge set by UZP, the Polish Public Procurement Office.

![Case summary](docs/zrzuty/01-sprawa-w-skrocie.png)

## What it does

- **Recognises the document type** of every PDF in a case (appeal, power of attorney, bank transfer) and writes JSON in the format defined by UZP. A document outside the known classes gets an empty `{}`.
- **Shows its evidence.** For every field an audit file records the quote, the page and the rule or model that produced it. In the web preview, clicking a field jumps to its page and highlights the quote.
- **Reads scans.** Pages without a text layer go through OCR by a vision model over an API, with Tesseract as an offline fallback.
- **Checks consistency across a case**: tax ID of the principal, the attorney and the transfer title.
- **New document classes without code.** One YAML file per class; two extra example classes are included and disabled by default.

![Field highlighted on the page](docs/zrzuty/02-pole-zaznaczone-na-stronie.png)

## How it works

```mermaid
flowchart LR
  PDF[PDF files] --> TXT[Text layer / OCR for scans]
  TXT --> CLS[Classification: signals from YAML, model only at low confidence]
  CLS --> EXT[Extraction engine: sections, labels, regex, normalisers]
  EXT --> LLM[Model fills gaps, answer must occur in the text]
  LLM --> OUT[JSON in UZP format + audit with quotes]
```

1. **Rules first.** The YAML engine fills fields from sections, labels, regular expressions, a dictionary of appeal grounds and normalisers for dates, amounts, bank accounts and BZP/TED numbers.
2. **The model only fills gaps.** An open-weights model (Gemma 4 26B-A4B through an EU-hosted OpenAI-compatible API) completes fields the rules missed, points to the party block in unlabelled documents and settles low-confidence classification. Any answer not found in the document text is rejected.
3. **Graceful degradation.** Without a key, or after repeated API errors, the run finishes on rules alone; a time budget switches remaining files to rules so output is always produced.
4. **Parallel processing.** Files and API calls run in parallel; 150 PDFs take about 4.5–5.5 minutes.

## Results

F1 on sets prepared without access to the rules (`docs/WYNIKI.md`):

| Set | F1 |
|---|---|
| UZP-style documents | 0.997 |
| Law-firm-style documents | 0.978 |
| UZP scans not seen during tuning | 0.988 |
| Tester's set with unusual layouts | 0.922 |

On the 60 UZP training cases the score is 1.000, but those are the cases the rules were written on. A comparison with smaller open models (Qwen 3.5 9B, Ministral 3 3B) and a rules-only run is in `docs/WYNIKI.md`; robustness to text perturbations is in `docs/KONTROLNY.md`.

## Tech stack

Python 3.13, pypdf, pypdfium2, Pillow, RapidFuzz, PyYAML, FastAPI, httpx · Gemma 4 26B-A4B and Mistral Small 3.2 24B (Apache-2.0, open weights) via Scaleway Generative APIs · Tesseract (optional) · Docker Compose · pytest.

## Run it locally

```bash
pip install -r requirements.txt
cp .env.example .env    # optional: LLM_API_KEY; without it only rules are used
python run.py           # ./input/<case>/*.pdf -> ./output/<case>/<name>.json
python run.py --web     # browser preview with upload: http://localhost:8000
```

Or with Docker (Tesseract with Polish is in the image):

```bash
docker compose run --rm odwolania2json   # ./input -> ./output
docker compose up web                    # http://localhost:8000
```

`./run.sh`, `start.bat` and `run.bat` do the same as `python run.py`. Tests: `pytest`. Quality on UZP data: `scripts/pobierz_dane.sh`, then `PYTHONPATH=src python -m odwolania2json.eval --pred output`.

The web preview also exposes a small REST API (`POST /api/sprawa`, `GET /api/sprawa/{id}`, ZIP download, `DELETE`), documented at `/docs`.

## Project structure

```
src/odwolania2json/   pipeline, PDF text and OCR, router, extraction engine, normalisation, LLM client, web preview, eval
config/klasy/         document classes in YAML (appeal, power of attorney, transfer)
config/klasy-demo/    example extra classes (disabled by default)
deploy/vm/            install and run instructions for the evaluation machine
tests/                pytest suite with fictitious fixture documents
docs/                 architecture, how to add a class, results, screenshots
```

## Status

Hackathon project, not maintained. Code comments, configuration and documentation are in Polish.

More of my work: [madejski.ai](https://madejski.ai)
