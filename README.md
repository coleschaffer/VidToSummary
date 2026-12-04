# VidToSummary — AI Video Transcription & Summarization Web App

[![Node.js + Express](https://img.shields.io/badge/Node.js-Express-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org)
[![AssemblyAI](https://img.shields.io/badge/Transcription-AssemblyAI-38bdf8?style=flat-square)](https://www.assemblyai.com)
[![Anthropic Claude](https://img.shields.io/badge/Summaries-Anthropic%20Claude-000000?style=flat-square&logo=anthropic)](https://www.anthropic.com)
[![FFmpeg.wasm](https://img.shields.io/badge/Browser%20Audio-FFmpeg.wasm-007808?style=flat-square)](https://ffmpegwasm.netlify.app)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org)

> **Upload video files, paste YouTube links, or drop in Meta Ad Library URLs → extract audio in-browser with FFmpeg.wasm, transcribe with AssemblyAI, and generate structured AI summaries with Anthropic Claude.**

**VidToSummary** is a full-stack video transcription, downloading, and AI summarization app designed for marketers, researchers, and content creators. It handles large uploads smoothly with client-side audio extraction, queued background jobs, PostgreSQL persistence, and a built-in admin analytics dashboard.

---

## Architecture

```mermaid
flowchart LR
    IN["Video Upload · YouTube URL<br/>or Meta Ad Library URL"] --> FF["Client-Side FFmpeg.wasm<br/>Fast Audio Extraction"]
    FF --> API["Express Server + Job Queue<br/>(Rate Limiting & Status Polling)"]
    API --> AAI["AssemblyAI<br/>Speech-to-Text Transcription"]
    AAI --> CLAUDE["Anthropic Claude<br/>Structured AI Summary"]
    CLAUDE --> PG["PostgreSQL + Admin Dashboard<br/>(/admin stats & exports)"]
```

---

## Key Features

- **Direct Video File Upload:** Extracts audio directly in the browser with vendored `FFmpeg.wasm` before upload for faster transfers and lower bandwidth, with async job status polling.
- **YouTube Integration:** Pull live/standard YouTube transcripts (`/api/youtube/transcript`, `/api/youtube/live-transcript-start`) and trigger background video downloads.
- **Meta Ad Library Support:** Extract transcripts and download creatives directly from Meta Ad Library URLs (`/api/metaads/transcript`, `/api/metaads/download-start/:adId`).
- **Claude AI Summarization:** Turn raw transcripts into clean, structured summaries via Anthropic's SDK (`/api/summarize`).
- **Admin Dashboard (`/admin`):** Password-protected dashboard with usage stats, video/summary history, and transcript downloads.
- **Production-Ready Deployment:** Includes `Dockerfile` and `railway.toml` for one-click Railway or container deployment.

---

## Quick Start Walkthrough

### Prerequisites
- **Node.js 18+**
- **AssemblyAI API key** (`ASSEMBLYAI_API_KEY`)
- **Anthropic API key** (`ANTHROPIC_API_KEY`)
- *(Optional)* PostgreSQL `DATABASE_URL` for persistent history and admin stats

### 1. Clone & install

```bash
git clone https://github.com/coleschaffer/VidToSummary.git
cd VidToSummary
npm install
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

Set your API keys inside `.env`:

```env
ASSEMBLYAI_API_KEY=your_assemblyai_key
ANTHROPIC_API_KEY=your_anthropic_key
# Optional: DATABASE_URL, ADMIN_PASSWORD, PORT
```

### 3. Run locally

```bash
npm start
```

Open **`http://localhost:3000`** in your browser (and `/admin` for the admin dashboard).

### 4. Deploy with Docker or Railway

```bash
docker build -t vidtosummary .
docker run -p 3000:3000 --env-file .env vidtosummary
```

Or connect the repo directly to [Railway](https://railway.app) using the included `railway.toml` and `Dockerfile`.

---

## Documentation

Full technical docs live in [`docs/`](docs/):

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — System architecture and async job flows
- [`docs/API.md`](docs/API.md) — Complete HTTP API reference
- [`docs/BACKEND.md`](docs/BACKEND.md) — Express server, queue, and job lifecycle
- [`docs/FRONTEND.md`](docs/FRONTEND.md) — Browser UI, FFmpeg.wasm extraction, and state
- [`docs/CONFIGURATION.md`](docs/CONFIGURATION.md) — All environment variables and runtime knobs
- [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) — Local & Railway deployment walkthrough
- [`docs/CODEBASE_REFERENCE.md`](docs/CODEBASE_REFERENCE.md) — File-by-file source guide
