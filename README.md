# Cognitive-Behavioral-Profiling-Engine
A lightweight, serverless behavioral assessment tool built to measure **how** users process information in real time rather than relying on self-reported personality quizzes.

## How It Works

Instead of asking users how they think, the engine captures live interaction telemetry during decision-making scenarios:
1. **Processing Speed (S):** Measures response latency (time-to-first-click) and answer revisions relative to a baseline reading time.
2. **Data Depth (D):** Tracks whether the user inspects hidden context tabs and weighs systemic variables before committing.
3. **Habit & Style Inference:** Maps the user onto a 2×2 Cognitive Quadrant (*Rapid Responder*, *Agile Synthesizer*, *Deliberate Architect*, or *Cautious Verifier*) and prescribes their communication style, learning loop, decision-making guardrails, and ideal roles.

## Features

- **Zero-Backend Hosting:** Runs completely client-side via GitHub Pages (`index.html`).
- **Visit & Longitudinal Tracking:** Uses browser `localStorage` to assign a persistent anonymous User ID and count repeat visits.
- **Automated Cloud Telemetry:** Silently logs session scores, visit counts, and raw millisecond telemetry to a connected Google Sheet via Google Apps Script.
- **Instant Exports & Sharing:** Built-in client-side **PDF report generator**, **JSON profile downloader**, and **Web Share API** integration.

## Repository Structure

```text
├── index.html   # Complete frontend UI, telemetry tracker, scoring engine, and export tools
└── README.md    # Project documentation and setup guide
```

## Setup & Deployment

1. **Google Sheet Backend:**
   - Open a Google Sheet → **Extensions → Apps Script**.
   - Paste the `doPost(e)` webhook script and deploy as a **Web App** (*Execute as: Me*, *Who has access: Anyone*).
   - Paste the generated Web App URL into `GOOGLE_SHEET_WEBHOOK` inside `index.html`.
2. **GitHub Pages Hosting:**
   - Go to **Settings → Pages** in this repository.
   - Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`, and click **Save**.
