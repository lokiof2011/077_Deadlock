# Phishing Shield (HV-0077-Deadlock)

A browser extension + backend service that detects phishing and smishing (SMS phishing) attempts in real time.

## Overview
- **Chrome Extension** — runs heuristic checks on every page (URL patterns, typosquatting, mismatched login forms, hidden text, obfuscated scripts), escalates ambiguous cases to an AI model, and blocks high-risk pages with a warning overlay.
- **Backend (FastAPI)** — a standalone service for domain-permutation scanning and SMS/screenshot (OCR) smishing analysis.

## Architecture
Page load → content.js (DOM heuristics)
→ background.js (URL heuristics + Safe Browsing check)
→ if ambiguous → Groq AI analysis
→ combined score → block overlay if ≥ threshold

## Setup

### Extension
1. Go to `chrome://extensions`
2. Enable Developer Mode
3. Click "Load unpacked" and select the `extension/` folder


### Backend
```bash
cd server
pip install -r requirements.txt
python main.py
```
Requires [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed separately. Server runs at `http://localhost:8000`.

## Configuration
Set these as environment variables (do not commit real keys):
- `SAFE_BROWSING_API_KEY`
- `GROQ_API_KEY`

## API Endpoints
- `POST /api/scan-domain` — `{ "domain": "example.com" }` → risk score + typosquat permutations
- `POST /api/scan-sms` — form data (`sms_text` and/or `image`) → risk score + OCR-extracted text


