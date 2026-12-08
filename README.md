# Compliance Scanner (LabelGuard AI)
 
**AI-powered Legal Metrology compliance scanning for packaged products and e-commerce listings.**
 
Compliance Scanner reads product label photos and online product listings, extracts the mandatory declarations, and checks them against the **Legal Metrology (Packaged Commodities) Rules, 2011** (including the Rule 6(10) e-commerce requirements). It reports what is missing, badly formatted, or printed too small, and gives inspectors and citizens a dashboard, a mobile app, and downloadable reports.
 
Built for Smart India Hackathon (SIH).
 
---
 
## Table of Contents
 
- [What it checks](#what-it-checks)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [API overview](#api-overview)
- [Testing](#testing)
- [Accuracy and known limitations](#accuracy-and-known-limitations)
- [Security notes](#security-notes)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
 
---
 
## What it checks
 
Every packaged commodity sold in India must carry a set of mandatory declarations. The rule engine (`rules.json`, `backend/app/core/legal_metrology_rules.json`) validates:
 
| Declaration | What is verified |
|-------------|------------------|
| Maximum Retail Price (MRP) | Present, with "inclusive of all taxes" wording |
| Net quantity | Present, in metric units (g, kg, ml, l) |
| Manufacture / packing date | Present, in `MM/YYYY` format |
| Expiry / best-before date | Present on perishable, food, and cosmetic items |
| Manufacturer / packer / importer | Name and complete address |
| Consumer care details | Phone, email, or address for complaints |
| Country of origin | Present, especially for imported goods |
| Unit sale price | Where the product category requires it |
| **Font height** | Measured in millimetres and compared against the minimum for the package size (Table I) |
 
Each finding is classified as `missing`, `incorrect_format`, or `undersized_font`, and the overall scan is marked **COMPLIANT** or **NON_COMPLIANT**.
 
## Features
 
**Scanning**
- Single-image scan with an interactive canvas that draws bounding boxes around detected declarations
- Batch scanning of many images or URLs, with live progress, via Celery or an in-process fallback when Redis is unavailable
- E-commerce audit (Amazon, Flipkart, BigBasket) that combines the listing's HTML specification tables with its product images, so a violation is only raised when a declaration is missing from both
- Real-world font-size measurement using coin, card, or known-package-width calibration, plus on-device AR caliper capture
 
**Extraction pipeline**
- OpenCV preprocessing (deskew, CLAHE contrast, glare suppression)
- Multi-engine OCR (PaddleOCR, EasyOCR, Tesseract)
- Regex and spatial-layout field classifier tuned to Indian packaging conventions
- Gemini / Groq / OpenRouter vision fallback, called only for missing or low-confidence fields to keep latency and cost down
 
**Platform**
- Role-based access (`admin`, `inspector`, `viewer`, `citizen`) with JWT authentication
- PDF and Word (`.docx`) audit reports
- Compliance ledger and re-inspection ticket queue
- QR-based public product verification and a citizen "Trust lookup"
- Product intelligence: expiry tracking, nutrition analysis, audience suitability, package damage check, consumption prediction
- Multilingual AI chatbot and voice assistant; dashboard strings in English, Hindi, Kannada, Malayalam, Tamil, and Telugu
- Flutter mobile app with camera capture and an offline upload queue
 
## Architecture
 
![Architecture diagram](docs/architecture.png)
 
The system has four layers:
 
1. **Web dashboard** (React): upload, scan results, trust lookup, analytics, and the citizen queue, all talking to the backend through an API client.
2. **Backend platform** (FastAPI): the API application mounts the auth, scan, intelligence, ledger, report, and ticket routers and dispatches long-running work to background tasks.
3. **Scan and analysis**: OCR engine, compliance rule engine, expiry intelligence, and QR verification.
4. **Records and review**: reports, compliance ledger, scan repository, re-inspection tickets, and the relational database.
 
## Tech stack
 
| Layer | Technology |
|-------|------------|
| Backend API | Python 3.11, FastAPI, Pydantic, SQLAlchemy 2.0 (async), asyncpg, Alembic |
| OCR and vision | OpenCV, PaddleOCR, EasyOCR, Tesseract, Google Gemini (`google-genai`) |
| Background jobs | Celery 5.4, Redis 7 |
| Storage | PostgreSQL 15, MinIO (S3-compatible) |
| Reports | ReportLab (PDF), python-docx (Word) |
| Web dashboard | React 19, TypeScript, Vite, Tailwind CSS 4, Recharts |
| Mobile app | Flutter / Dart (`image_picker`, `sqflite`, `connectivity_plus`) |
| Scraper | Scrapy, Requests |
| Deployment | Docker, Docker Compose, Nginx |
 
## Project structure
 
```
Compliance_Scanner/
├── backend/                       # FastAPI service
│   ├── app/
│   │   ├── main.py                # App entry point, middleware, router registration
│   │   ├── core/                  # Config, database, auth, Celery, rule JSON files
│   │   ├── models/                # SQLAlchemy models
│   │   ├── schemas/               # Pydantic schemas
│   │   ├── routers/               # auth, scans, reports, ledger, tickets, intelligence, health
│   │   ├── services/              # OCR, classifier, rule engine, font analyzer, e-commerce, etc.
│   │   └── tasks/                 # Celery task definitions
│   ├── alembic/                   # Database migrations
│   ├── tests/                     # Pytest suite and benchmark image dataset
│   ├── Dockerfile
│   └── requirements.txt
├── compliance-dashboard/          # React + TypeScript web dashboard
│   └── src/ (pages, components, services, i18n, types)
├── compliance-scanner-mobile/     # Flutter mobile app
│   └── lib/ (screens, services, models)
├── scraper/                       # Scrapy e-commerce category scraper
├── docs/architecture.png          # Architecture diagram
├── rules.json                     # Top-level Legal Metrology rule summary
├── docker-compose.yml             # Full stack orchestration
├── .env.example                   # Environment variable template
├── verify_laptop_env.py           # Local environment diagnostic (Windows / CUDA)
└── DEPLOYMENT.md                  # Deployment guide
```
 
## Getting started
 
### Option A: Docker Compose (recommended)
 
Prerequisites: Docker Engine 24+ and Docker Compose 2.20+.
 
```bash
git clone https://github.com/ajaikumar18/Compliance_Scanner.git
cd Compliance_Scanner
 
# Optional: provide vision API keys for the GenAI fallback
export GEMINI_API_KEY=your_key
export GROQ_API_KEY=your_key
 
docker-compose up -d --build
 
# Create / update the database schema
docker-compose exec backend alembic upgrade head
```
 
This starts PostgreSQL, Redis, MinIO, the backend, a Celery worker, and the dashboard.
 
| Service | URL |
|---------|-----|
| Web dashboard | http://localhost:3000 |
| API docs (Swagger) | http://localhost:8000/docs |
| Health check | http://localhost:8000/health |
| MinIO console | http://localhost:9001 |
| PostgreSQL | `localhost:5433` |
 
### Option B: Run components locally
 
**Backend**
 
```bash
cd backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
 
cp ../.env.example ../.env        # then edit the values
 
alembic upgrade head
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
 
Tesseract must be installed on the system for the Tesseract OCR engine. Run `python verify_laptop_env.py` from the repo root to diagnose your OCR / GPU setup.
 
**Celery worker** (optional; without Redis the backend falls back to an in-process batch runner)
 
```bash
cd backend
celery -A app.core.celery_app worker --loglevel=info --concurrency=4
```
 
**Web dashboard**
 
```bash
cd compliance-dashboard
npm install
npm run dev
```
 
The dashboard calls `http://localhost:8000` by default; override it with `VITE_API_BASE_URL`.
 
**Mobile app**
 
```bash
cd compliance-scanner-mobile
flutter pub get
flutter run
```
 
The app defaults to `http://10.0.2.2:8000` on the Android emulator. For a physical device, set the backend URL to your machine's LAN IP.
 
**E-commerce scraper**
 
```bash
python scraper/ecommerce_scraper.py \
  --url "https://www.amazon.in/s?k=biscuits" \
  --max-pages 2 \
  --backend-url "http://localhost:8000/scan/batch"
```
 
The scraper respects `robots.txt`, uses randomized delays, stages images locally, and submits them to the backend batch endpoint.
 
## Configuration
 
Copy `.env.example` to `.env` and set:
 
| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `REDIS_URL` | Redis broker / result backend |
| `GEMINI_API_KEY` | Google Gemini vision key (optional, enables GenAI fallback) |
| `GROQ_API_KEY` | Groq vision key (optional fallback; used by `docker-compose.yml`) |
| `OPENROUTER_API_KEY` / `OPENROUTER_MODEL` | OpenRouter access and model (default `google/gemini-2.5-flash`) |
| `JWT_SECRET_KEY` | Secret used to sign auth tokens |
| `MINIO_ENDPOINT` / `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | MinIO object storage |
 
> The GenAI keys are optional. Without them the scanner still runs on local OCR and regex classification, but low-confidence fields will not get the vision fallback.
 
## API overview
 
Full interactive documentation is at `/docs` when the backend is running.
 
| Area | Example endpoints |
|------|-------------------|
| Auth | `POST /auth/login`, `GET /auth/me`, `GET /auth/notifications` |
| Scans | `POST /scans/batch`, `POST /scans/batch/queue`, `POST /scans/ecommerce`, `GET /scans/batch/{batch_id}/status`, `GET /scans` |
| Reports | `/reports/...` (PDF and Word export) |
| Ledger and tickets | `/ledger/...`, `/tickets/...` |
| Intelligence | `GET /verify/{verification_id}`, `POST /chat`, `POST /damage-check`, `POST /consumption/predict`, `GET /expiry/records`, `GET/POST /tts` |
| Health | `GET /health` |
 
## Testing
 
```bash
cd backend
 
# Unit and integration tests
pytest tests/ -v
 
# Via Docker
docker-compose exec backend pytest tests/ -v
```
 
The test suite covers the rule engine, auth and RBAC, the compliance ledger, barcode and e-commerce extraction, and Celery scan flows. `tests/benchmark_dataset/` contains label images used for accuracy benchmarking.
 
## Accuracy and known limitations
 
Results on synthetic and curated benchmarks are strong, but real-world phone photos are harder. Measured field-level accuracy on real packaging photographs (from the handover report):
 
| Field | Real-world accuracy |
|-------|--------------------:|
| MRP | 95.2% |
| Net quantity | 92.4% |
| Country of origin | 89.6% |
| Manufacturer details | 84.8% |
| Consumer care details | 82.1% |
| Dates (manufacture / expiry) | 78.5% |
| Font height (mm) | 66.0% |
 
Font-height measurement is the weakest area: without a reference object or known package width, millimetre estimates from a 2D photo are approximate. Treat results as **decision support for officer verification, not a final legal finding.**
 
Other known limitations:
- Anti-bot defences on Amazon / Flipkart can rate-limit scraping
- Curved surfaces (cans, bottles) distort OCR text
- Glare on metallic pouches can obscure printed text
- South Indian script OCR (Tamil, Telugu, Kannada) needs additional model loading
 
See `COMPLIANCE_SCANNER_HANDOVER_REPORT.md` and `pitch_deck_accuracy_report.md` for the full benchmark methodology and numbers.
 
## Security notes
 
Before using this beyond a local demo:
 
- `docker-compose.yml` and `DEPLOYMENT.md` contain hardcoded development credentials (database password, MinIO keys, JWT secret). **Replace them with your own secrets** and load them from environment variables or a secrets manager.
- Never commit a real `.env` file or API keys.
- The login route in `backend/app/routers/auth.py` accepts demo usernames for development. Replace this with real user management before any production deployment.
- Do not expose PostgreSQL, Redis, or MinIO ports publicly.
 
## Documentation
 
| Document | Purpose |
|----------|---------|
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Architecture, environment variables, and Docker deployment |
| [COMPLIANCE_SCANNER_HANDOVER_REPORT.md](./COMPLIANCE_SCANNER_HANDOVER_REPORT.md) | Full technical handover, code walkthrough, and benchmarks |
| [PROJECT_ASSESSMENT.md](./PROJECT_ASSESSMENT.md) | Project assessment |
| [PROJECT_PRESENTATION.md](./PROJECT_PRESENTATION.md) | Presentation material |
| [pitch_deck_accuracy_report.md](./pitch_deck_accuracy_report.md) | Benchmark scorecard |
| [backend/README.md](./backend/README.md) | Backend setup and database schema |
 
## Roadmap
 
- Playwright-based stealth scraping for e-commerce listings
- Cylindrical surface unwrapping for cans and bottles
- Learned document-layout model to replace regex and proximity heuristics
- Manufacturer verification against the Ministry of Corporate Affairs registry
- Multilingual OCR for Tamil, Telugu, and Kannada declarations
 
## Contributing
 
1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes and push the branch
4. Open a Pull Request
 
## License
 
No license has been specified yet. Add a `LICENSE` file to clarify how others may use this project.
 
## Author
 
**Ajai Kumar**: [@ajaikumar18](https://github.com/ajaikumar18)
 
