# FounderBlindspot — AI Startup Assumption Auditor

A Vercel-ready React + TypeScript prototype for auditing startup assumptions, prioritizing risks, and planning low-cost validation experiments.

## What works in this demo

- Overview dashboard with metrics, risk distribution, priority blindspots, and recent audits.
- Multi-step startup audit creation.
- StudyPilot sample startup with clearly labelled sample/demo evidence.
- Assumption register with explainable impact/uncertainty scoring, evidence status, and founder review state.
- Assumption detail drawer with accept, challenge, and request-more-evidence actions.
- Validation experiment creation, status updates, result capture, and learning notes.
- Evidence library with search, type filtering, provenance and reliability notes.
- Audit history, search, deletion, workspace settings, and sample reset.
- Local persistence in the browser via `localStorage`.
- Classical light theme, responsive layout, no API key required.

## Important demo limitations

This project does **not** call an external AI provider or independently retrieve/verify live sources. Its seeded findings are illustrative and its risk scores use a transparent heuristic. The UI labels simulated demo analysis, sample data, and evidence limitations instead of presenting them as verified research.

## Run locally

Requires Node.js 18+ (Node.js 20+ recommended).

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

## Deploy to Vercel

1. Extract this ZIP.
2. Push the project folder to a GitHub repository.
3. In Vercel, choose **Add New → Project** and import that repository.
4. Vercel should detect Vite automatically. If prompted, set:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Output directory: `dist`
5. Deploy. No environment variables are required for the demo.

## Suggested demo path

1. Open Overview.
2. Click **Open audit** on StudyPilot or use **Restore sample**.
3. Open a high-risk assumption.
4. Inspect the evidence limitations and recommendation.
5. Accept, challenge, or request more evidence.
6. Open Validation experiments and update an experiment's status or record a result.
7. Add a source note in Evidence library.

## Stack

- React
- TypeScript
- Vite
- CSS (custom design system)
- Lucide React icons
- Browser localStorage

## Project structure

```text
founderblindspot/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── src/
    ├── App.tsx
    ├── main.tsx
    └── styles.css
```
