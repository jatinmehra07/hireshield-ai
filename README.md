# HireShield AI — Recruitment Threat Intelligence

A multi-modal recruitment threat intelligence and corporate forensics engine designed to help job seekers detect fraudulent offers, fake HR calls, and employment scams (message analysis, offer-letter/image upload, HR call checks, and company CIN verification).

**Live Demo (Vercel):** [ai-dteect.vercel.app](https://ai-dteect.vercel.app) · **Full-Stack Server (Render):** [ai-dteect.onrender.com](https://ai-dteect.onrender.com) *(Render free tier may take ~30–60s to wake)*

![HireShield AI Live Preview](./docs/preview.png)

## Architecture & Key Capabilities

- **Frontend (`src/`):** React 19 + Vite 8 + TypeScript + Tailwind CSS v4 interface with Motion transitions and Lucide icons.
- **Node/Express API Layer (`server.ts`):** TypeScript server integrating `@google/genai` for server-side Gemini analysis.
- **Python Forensics Backend (`backend/`):** FastAPI service (`main.py`, `osint_engine.py`) combining:
  - **OSINT & Domain Checks:** `python-whois` and `dnspython` for corporate domain and DNS verification.
  - **Visual / Document Forensics:** `opencv-python-headless`, `pillow`, and `numpy`.
  - **AI Reasoning:** `google-genai` for multi-modal threat classification.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, Motion
- **Backend:** Express (`tsx`), FastAPI, Uvicorn, Pydantic
- **AI & Forensics:** Google Gemini (`@google/genai` / `google-genai`), OpenCV, Pillow, NumPy, python-whois, dnspython
- **Deployment Config:** `vercel.json`

## Getting Started

### 1. Frontend & Express Server

```bash
npm install
npm run dev
```

### 2. Python OSINT Backend

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate  |  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Configure your required Gemini API credentials via `.env` (never commit secrets).

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the development server (`tsx server.ts`) |
| `npm run build` | Build the production Vite bundle |
| `npm run lint` | Run TypeScript type checking (`tsc --noEmit`) |
