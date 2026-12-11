# DeepVerify — AI-Powered Deepfake Detection Platform

A full-stack deepfake detection platform that uses **5 ML models** with an adaptive smart-routing system to analyze images for AI manipulation. Features Grad-CAM heatmap visualization, forensic metadata analysis, reverse image search, and multi-language support.

## Demo

> Screenshots coming soon

## Features

- **Multi-Model Analysis** — 5 detection models run in parallel, with DeepVerify as the master verdict engine
- **Adaptive Smart Routing** — Automatically chooses between metadata analysis and visual AI depending on whether EXIF data exists
- **Grad-CAM Heatmaps** — Visual overlay showing which regions of an image triggered fake detection
- **Forensic Metadata Analyzer** — Extracts EXIF, encoding characteristics, and AI generation signatures (C2PA)
- **PDF Forensic Reports** — Downloadable professional forensic analysis reports
- **Reverse Image Search** — Upload an image to find similar images across the web (Cloudflare R2 or local storage)
- **Multi-Language Support** — 8 languages: English, Spanish, French, German, Hindi, Chinese, Japanese, Arabic
- **User Authentication** — JWT-based auth with registration, login, and profile management
- **Dashboard** — View analysis history with per-user analysis numbering
- **Membership System** — Free tier (10 detections) and Pro tier with Stripe integration
- **Demo Mode** — Try the platform with a sample image without uploading your own
- **Background Processing** — Analysis runs in background threads (with optional Celery/Redis for production)
- **Docker Support** — Full docker-compose setup with PostgreSQL and Redis

## Tech Stack

### Backend
- **FastAPI** — REST API framework
- **TensorFlow / Keras** — ResNet50, EfficientNetB0, XceptionNet, MobileNetV2 models
- **PyTorch** — DeepVerify adaptive detection model (Patch-MIL architecture)
- **SQLAlchemy** — ORM with SQLite (dev) or PostgreSQL (prod)
- **Celery + Redis** — Optional async task queue for production
- **Cloudflare R2 / boto3** — Cloud storage for reverse image search
- **ReportLab** — PDF forensic report generation
- **Stripe** — Payment processing for Pro membership

### Frontend
- **Next.js 14** — React framework with Pages Router
- **TypeScript** — Type-safe frontend code
- **Tailwind CSS** — Utility-first styling
- **shadcn/ui** — Component library (Radix UI primitives)
- **Framer Motion** — Page transitions and animations
- **Recharts** — Data visualization for analysis results
- **next-i18next** — Internationalization (8 languages)
- **React Query** — Server state management

## Architecture

```
Client (Next.js)  ──HTTP──>  FastAPI Backend  ──>  ML Models (parallel)
                                   │                    ├── DeepVerify (adaptive master)
                                   │                    ├── ResNet50 (Keras)
                                   │                    ├── EfficientNetB0 (Keras)
                                   │                    ├── XceptionNet (Keras)
                                   │                    └── MobileNetV2 (Keras)
                                   │
                                   ├── SQLite/PostgreSQL (jobs, users, results)
                                   ├── Cloudflare R2 (reverse image storage)
                                   └── Stripe (payments)
```

## Model Details

| Model | Framework | Input Size | Role |
|-------|-----------|-----------|------|
| **DeepVerify** | PyTorch (Patch-MIL) | 224x224 | Master verdict — adaptive routing between metadata and visual analysis |
| **ResNet50** | Keras/TensorFlow | 224x224 | Visual breakdown model with Grad-CAM heatmaps |
| **EfficientNetB0** | Keras/TensorFlow | 224x224 | Visual breakdown model with Grad-CAM heatmaps |
| **XceptionNet** | Keras/TensorFlow | 299x299 | Visual breakdown model with Grad-CAM heatmaps |
| **MobileNetV2** | Keras/TensorFlow | 224x224 | Visual breakdown model with Grad-CAM heatmaps |

DeepVerify uses a smart routing approach:
1. Checks image metadata for AI generation signatures (C2PA, EXIF anomalies)
2. If metadata is stripped, falls back to visual AI analysis using a Patch-based MIL detector
3. The Keras models provide supporting heatmap visualizations for user review

## Getting Started

### Prerequisites

- Python 3.10+ (3.12 recommended)
- Node.js 18+
- Git

### Backend Setup

```bash
# Clone the repository
git clone https://github.com/kartikjain01/DeepFakeDetection.git
cd DeepFakeDetection

# Create and activate virtual environment
cd backend
python3 -m venv venv
source venv/bin/activate        # macOS/Linux
# venv\Scripts\activate.bat     # Windows

# Install dependencies
pip install -r requirements.txt

# Download ML models (downloads from Cloudflare R2, ~500MB total)
python -m app.download_models

# Start the backend server
uvicorn app.main:app --reload --port 8000
```

The backend will be running at `http://localhost:8000`. On first startup, it automatically downloads the ML models if not present.

### Frontend Setup

```bash
# In a new terminal, from the project root
cd frontend

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local if your backend runs on a different port

# Start the development server
npm run dev:frontend
```

The frontend will be running at `http://localhost:3000`.

> **Tip:** You can also run both frontend and backend together with `npm run dev` from the `frontend/` directory (uses concurrently).

### Docker Setup

```bash
# From the project root
docker-compose up
```

This starts:
- **API server** on port 8000
- **Celery worker** for background processing
- **PostgreSQL** database
- **Redis** for task queue

### Windows Notes

- **PyTorch:** If `pip install torch` fails, get the correct command from [pytorch.org](https://pytorch.org/get-started/locally/)
- **TensorFlow:** May require [Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- Use `start-backend.bat` in the backend directory for a one-click start

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| `GET` | `/health` | No | Health check |
| `POST` | `/api/auth/register` | No | Register new user |
| `POST` | `/api/auth/login` | No | Login and get JWT token |
| `GET` | `/api/auth/me` | Yes | Get current user profile |
| `PUT` | `/api/auth/me` | Yes | Update user profile |
| `POST` | `/api/upload` | Yes | Upload image for deepfake analysis |
| `GET` | `/api/jobs/{id}` | No | Get analysis job status and results |
| `POST` | `/api/jobs/{id}/rerun` | Yes | Re-run analysis on existing job |
| `POST` | `/api/jobs/demo` | Yes | Run analysis on sample image |
| `GET` | `/api/dashboard` | Yes | Get user's analysis history |
| `POST` | `/api/analyze/metadata` | Yes | Extract forensic metadata from image |
| `POST` | `/api/analyze/metadata/download-report` | Yes | Generate PDF forensic report |
| `POST` | `/api/tools/reverse-image` | Yes | Upload image for reverse search |
| `GET` | `/api/uploads/{filename}` | No | Serve uploaded images |
| `GET` | `/api/heatmaps/{filename}` | No | Serve generated heatmaps |

## Project Structure

```
DeepFakeDetection/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI routes and app setup
│   │   ├── models_interface.py  # ML model loading, prediction, heatmaps
│   │   ├── deepfake_model.py    # Patch-based detector (DeepVerify)
│   │   ├── metadata_analyzer.py # Forensic metadata extraction
│   │   ├── forensics_report.py  # PDF report generation
│   │   ├── auth.py              # JWT authentication
│   │   ├── database.py          # SQLAlchemy database config
│   │   ├── models.py            # Database ORM models
│   │   ├── crud.py              # Database operations
│   │   ├── tasks.py             # Background task runner (Celery/threads)
│   │   ├── config.py            # Environment config (DB, Redis, Celery)
│   │   ├── storage.py           # File storage and cleanup
│   │   ├── payments.py          # Stripe payment routes
│   │   ├── support.py           # Support ticket routes
│   │   ├── contributions.py     # Community contribution routes
│   │   ├── download_models.py   # Model download script (R2/GitHub)
│   │   └── schemas*.py          # Pydantic request/response schemas
│   ├── models/                  # ML model files (downloaded at runtime)
│   ├── requirements.txt
│   └── Dockerfile
│
├── frontend/
│   ├── src/
│   │   ├── pages/               # Next.js pages
│   │   │   ├── index.tsx        # Landing page
│   │   │   ├── login.tsx        # Login page
│   │   │   ├── register.tsx     # Registration page
│   │   │   ├── dashboard.tsx    # Analysis history
│   │   │   ├── [id].tsx         # Analysis results page
│   │   │   ├── membership.tsx   # Pro membership
│   │   │   ├── settings.tsx     # User settings
│   │   │   ├── contribute.tsx   # Community contributions
│   │   │   ├── sample.tsx       # Demo analysis
│   │   │   ├── diagnostic.tsx   # System diagnostics
│   │   │   └── tools/           # Metadata analyzer, reverse search
│   │   ├── components/          # React components (shadcn/ui)
│   │   ├── lib/                 # API client, Supabase, utilities
│   │   └── hooks/               # Custom React hooks
│   ├── public/
│   │   └── locales/             # i18n translation files (8 languages)
│   ├── .env.example             # Environment variable template
│   ├── package.json
│   ├── tailwind.config.js
│   └── next.config.js
│
├── data/                        # Runtime data (not in git)
│   ├── uploads/                 # User uploaded images
│   └── heatmaps/                # Generated Grad-CAM heatmaps
│
├── docker-compose.yml           # Docker setup (API + Worker + Postgres + Redis)
├── railway.json                 # Railway deployment config
└── railway.toml                 # Railway build settings
```

## Environment Variables

### Backend (optional — works out of the box with defaults)

| Variable | Default | Description |
|----------|---------|-------------|
| `DATABASE_URL` | `sqlite:///./deepfake.db` | Database connection string |
| `FRONTEND_ORIGINS` | `http://localhost:3000` | CORS allowed origins |
| `USE_CELERY` | `false` | Enable Celery task queue |
| `REDIS_URL` | `redis://localhost:6379/0` | Redis connection |
| `R2_ACCOUNT_ID` | — | Cloudflare R2 account (for reverse image search) |
| `R2_ACCESS_KEY_ID` | — | Cloudflare R2 access key |
| `R2_SECRET_ACCESS_KEY` | — | Cloudflare R2 secret key |
| `R2_BUCKET_NAME` | — | Cloudflare R2 bucket name |
| `R2_PUBLIC_URL` | — | Cloudflare R2 public URL |
| `STRIPE_SECRET_KEY` | — | Stripe secret key (for payments) |
| `STRIPE_WEBHOOK_SECRET` | — | Stripe webhook secret |

### Frontend

| Variable | Default | Description |
|----------|---------|-------------|
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000` | Backend API URL |

## License

MIT
