# RESUMIND — AI Resume Analyzer

A small client-side React app that converts PDFs to images and provides AI-powered resume feedback (ATS, tone, content, structure, skills) via a Puter AI integration.

## Features
- Upload PDF resumes and view them as images
- Per-resume AI feedback with structured scores and tips
- Sample resume data for local testing
- Uses Puter.js for local file/KV and AI integrations

## Tech stack
- React 19 + TypeScript
- React Router (server/dev) for routing
- Vite for bundling and dev server
- pdfjs-dist for PDF -> image conversion
- Tailwind CSS for styling
- Puter.js (browser global) for AI/fs/kv integrations

## Quick start

Prerequisites: Node.js (18+ recommended) and npm or yarn.

Install dependencies:

```bash
npm install
# or
# yarn
```

Run development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Start the production server (serves the built router server):

```bash
npm run start
```

Type checking:

```bash
npm run typecheck
```

## Project structure (high level)

- `app/` — main React app and routes
  - `app/root.tsx` — HTML layout and app entry
  - `app/routes.ts` — route definitions
  - `app/components/` — UI components (Uploader, Navbar, ResumeCard, Summary, Score widgets)
  - `app/lib/` — utilities: `pdf2img.ts`, `puter.ts`, `utils.ts`
- `constants/` — sample resume data and AI instruction templates
- `public/` — static assets (including `pdf.worker.min.mjs`)

## Important notes
- The app expects `window.puter` (Puter.js) to be available in the browser; `app/root.tsx` injects a `<script src="https://js.puter.com/v2/"></script>` tag for this. If you don't have Puter available, the app will still run but features that call `puter` (AI, fs, kv) will be disabled.
- PDF conversion uses `pdfjs-dist` and the local worker at `public/pdf.worker.min.mjs`.
- Sample resume entries live in `constants/index.ts` and are useful for quickly seeing the UI without uploading files.

## Adding resumes / assets
- Put sample PDFs or images under `public/resumes/` and `public/images/` and update `constants/index.ts` with paths to test locally.

