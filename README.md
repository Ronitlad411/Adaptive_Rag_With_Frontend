# Adaptive RAG — Frontend

A Next.js + TypeScript frontend for an **Adaptive Retrieval-Augmented Generation** system. Upload any PDF, pick a vector-pruning strategy, and query the document with page-level source attribution. A built-in **Dev Mode** exposes the entire ingestion → chunking → embedding → pruning → retrieval pipeline for inspection and experimentation.

![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)
![Tailwind](https://img.shields.io/badge/TailwindCSS-3.4-06B6D4?logo=tailwindcss)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Architecture](#architecture)
- [Pruning Strategies](#pruning-strategies)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Scripts](#scripts)
- [Project Structure](#project-structure)
- [API Reference](#api-reference)
- [Backend Setup](#backend-setup)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Traditional RAG pipelines store every document chunk as a vector, which is wasteful for long documents with redundant content. **Adaptive RAG** applies one of five pruning strategies before storage, reducing index size while preserving answer quality. This repository is the **frontend** — a visually-rich inspector that lets you:

- Upload a PDF and watch it flow through the pipeline in real time.
- Compare pruning strategies side-by-side.
- Drill into per-chunk scores, thresholds, and embedding heatmaps.
- Query with tunable generation parameters (temperature, max tokens, MaxSim re-ranking).

Pair it with the [rag-pipeline-backend](https://github.com/Ujk768/rag-pipeline-backend) FastAPI service.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript 5 |
| UI | React 18, Tailwind CSS 3.4 |
| Animation | Framer Motion, GSAP |
| Styling system | Custom palette — moss, clay, cream, charcoal |
| Fonts | Plus Jakarta Sans, Cormorant Garamond, IBM Plex Mono |

The backend is a separate FastAPI service using `sentence-transformers` (`all-mpnet-base-v2`, 768d), `pgvector`, and a local LLM for generation.

---

## Features

### Normal Mode

A clean, focused flow for end users:

- Drag-and-drop PDF upload.
- Default "no pruning" strategy — all chunks stored.
- Ask a question, receive an answer with page-level citations.

### Dev Mode

Toggle `</>` in the top nav to reveal the full pipeline inspector:

1. **Pruning Strategy Selector** — switch between `none`, `cosine`, `cosine_whitened`, `kmeans`, and `mmr`. Changing strategy auto-resets the vector store.
2. **Pipeline Inspector** — collapsible steps covering ingestion, chunking, embedding, pruning, and storage.
3. **Pruning Report** — per-chunk scores, decision threshold, retention rate, min/max/mean/std score distribution.
4. **Embedding Visualizer** — sampled heatmap of the 768-dimensional vector for each chunk.
5. **Query Parameters** — temperature slider, max-token control, optional MaxSim re-ranking toggle.

### Smart Strategy Switching

Changing pruning strategies automatically calls `/reset` on the backend, preventing stale vectors from a prior run from contaminating the new one.

---

## Architecture

```
┌──────────────────┐        HTTP          ┌─────────────────────┐
│  Next.js App     │  ─────────────────▶  │  FastAPI Backend    │
│  (this repo)     │                      │  (separate repo)    │
│                  │                      │                     │
│  • UploadPanel   │                      │  • PyMuPDF ingest   │
│  • QueryPanel    │  ◀─── JSON ──────    │  • spaCy chunking   │
│  • DevModePanel  │                      │  • all-mpnet-base   │
│  • PruningPipe.  │                      │  • 5 pruners        │
│                  │                      │  • pgvector store   │
│  api.ts client   │                      │  • LLM generator    │
└──────────────────┘                      └─────────────────────┘
```

Client-side state lives in `src/app/page.tsx` and is passed down to the panels. All backend calls go through `src/lib/api.ts`, which is the single source of truth for DTO shapes.

---

## Pruning Strategies

| Strategy | Idea | Best for |
|---|---|---|
| `none` | Store every chunk verbatim | Short documents; baseline comparison |
| `cosine` | Prune chunks near the document centroid | Redundant corpora where central themes repeat |
| `cosine_whitened` | Cosine on decorrelated (whitened) vectors | Anisotropic embedding spaces |
| `kmeans` | Keep one representative per cluster | Large docs with clearly separable topics |
| `mmr` | Maximal Marginal Relevance — balance coverage & diversity | Heterogeneous, multi-topic documents |

---

## Getting Started

### Prerequisites

- Node.js 18.17+ (Next.js 14 requirement)
- npm 9+ (or pnpm / yarn)
- A running instance of the [RAG backend](https://github.com/Ujk768/rag-pipeline-backend) (see [Backend Setup](#backend-setup))

### Install

```bash
git clone https://github.com/<your-username>/adaptive-rag-frontend.git
cd adaptive-rag-frontend
npm install
```

### Configure

Copy the example env file and adjust:

```bash
cp .env.example .env.local
```

Edit `.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

### Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Production build

```bash
npm run build
npm run start
```

---

## Environment Variables

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `NEXT_PUBLIC_API_URL` | Yes | `http://localhost:8000` | Base URL of the RAG backend. Public because it's consumed by the browser. |

Never commit `.env.local` — it's ignored via `.gitignore`. Use `.env.example` as the template.

---

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start Next.js in development mode with hot reload |
| `npm run build` | Create an optimized production build |
| `npm run start` | Run the production build (requires `build` first) |
| `npm run lint` | Run ESLint using the Next.js config |

---

## Project Structure

```
adaptive-rag-frontend/
├── public/
│   └── favicon.svg
├── src/
│   ├── app/
│   │   ├── globals.css          # Tailwind base + custom utility classes
│   │   ├── layout.tsx           # Root layout, fonts, metadata
│   │   └── page.tsx             # Main page: nav, hero, interface
│   ├── components/
│   │   ├── UploadPanel.tsx      # PDF drop zone + strategy selector
│   │   ├── QueryPanel.tsx       # Question input, answer + sources
│   │   ├── DevModePanel.tsx     # Pipeline inspector container
│   │   └── PruningPipeline.tsx  # Per-chunk scores, embedding heatmap
│   └── lib/
│       └── api.ts               # Typed API client + DTOs
├── next.config.js
├── tailwind.config.ts           # Custom palette (moss/clay/cream/charcoal)
├── tsconfig.json                # Path alias: @/* → src/*
├── package.json
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

---

## API Reference

All endpoints are called against `NEXT_PUBLIC_API_URL`. Full type definitions live in `src/lib/api.ts`.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/upload?pruning_strategy=<s>` | Upload a PDF; starts background processing |
| `GET` | `/status` | Poll processing state (called every 1.5s) |
| `GET` | `/pruning-report` | Full per-chunk pruning statistics |
| `POST` | `/query` | Ask a question; returns answer + sources |
| `GET` | `/chunks?limit=N` | Fetch stored chunks with embeddings (dev mode) |
| `GET` | `/reset` | Clear pgvector + in-memory state |

### Example: Query payload

```json
{
  "query": "What are the main findings?",
  "temperature": 0.7,
  "max_new_tokens": 256,
  "use_maxsim": false
}
```

### Example: Query response

```json
{
  "query": "What are the main findings?",
  "answer": "The paper reports three primary findings...",
  "mode": "rag",
  "maxsim_applied": false,
  "sources": [
    { "page": 3, "text": "..." },
    { "page": 7, "text": "..." }
  ]
}
```

---

## Backend Setup

This frontend requires the companion FastAPI backend. See the [rag-pipeline-backend repo](https://github.com/Ujk768/rag-pipeline-backend) for full instructions. Quick start:

```bash
# Python deps
pip install fastapi uvicorn pymupdf spacy sentence-transformers transformers
pip install bitsandbytes accelerate psycopg2-binary pgvector python-dotenv
python -m spacy download en_core_web_sm

# Configure .env (DB credentials + HuggingFace token), then:
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Make sure PostgreSQL with the `pgvector` extension is running and reachable.

---

## Deployment

### Vercel (recommended)

1. Push this repo to GitHub.
2. Import into Vercel — the Next.js preset is auto-detected.
3. Set `NEXT_PUBLIC_API_URL` in project environment variables (point it at your hosted backend).
4. Deploy.

### Docker

A minimal Dockerfile is not included yet — standard `next start` works behind any Node-capable host (Fly.io, Railway, Render, a bare VPS). Build once, then run `node_modules/.bin/next start -p $PORT`.

---

## Contributing

Contributions, bug reports, and feature ideas are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the workflow.

---

## License

Released under the [MIT License](./LICENSE).
