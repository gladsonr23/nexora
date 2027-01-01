# Nexora

**A student workspace for planning, learning, and focused study.**

Nexora brings study materials, revision tools, planning, and progress tracking into one dashboard.

<p align="center">
  <a href="https://nexora-eta-ochre.vercel.app/"><strong>Open the live demo</strong></a>
  ·
  <a href="https://github.com/gladsonr23/nexora">View source</a>
</p>

## Screenshots

The screenshots show the public sample workspace. They are live captures of the deployed demo.

![Nexora overview showing the study plan, focus timer, and learning tools](https://image.thum.io/get/width/1600/crop/900/noanimate/https://nexora-eta-ochre.vercel.app/)

![Full-page Nexora overview with the study dashboard and tool library](https://image.thum.io/get/width/1200/fullpage/noanimate/https://nexora-eta-ochre.vercel.app/)

## Features

- **Overview dashboard** with a daily study plan, focus timer, study snapshot, and shortcuts to learning tools.
- **Vault** for organizing study materials.
- **SyllabusToSchedule** for turning course material into a study plan.
- **One-Shot Summarizer** for creating concise study summaries.
- **FlashLoop** for reviewing flashcards.
- **NoteToQuiz** for turning notes into practice questions.
- **AI Study Assistant** with PDF-grounded answers and page citations.
- **Focus Mode** with a 25-minute timer.
- **Progress Analytics** for reviewing study activity.
- **Prof Pattern Detector** for analyzing question papers.
- Light and dark themes.

The public demo opens in a sample workspace and does not require sign-in. Sample metrics and tasks are example content.

## Stack

- **Frontend:** HTML, CSS, and JavaScript
- **API:** Node.js and Express
- **AI and search:** Gemini generation and embeddings
- **OCR:** NVIDIA Nemotron OCR and Tesseract.js
- **Authentication:** Clerk
- **Deployment:** Vercel

## Run locally

Use Node.js 24 or newer.

1. Clone the repository and install the API dependencies.

   ```sh
   git clone https://github.com/gladsonr23/nexora.git
   cd nexora/nexora-api
   npm install
   cp .env.example .env
   ```

2. In the first terminal, install the API dependencies and create its environment file.

   \`\`\`sh
   cd nexora-api
   npm install
   cp .env.example .env
   \`\`\`

3. Add the provider keys you need to `.env`. For example, Gemini-backed answers and embeddings need `GEMINI_API_KEY`. OCR and authentication settings are documented in [nexora-api/.env.example](nexora-api/.env.example). Keep secret keys on the API server.

4. Start the API.

   ```sh
   npm start
   ```

4. In a second terminal, serve the frontend from the repository root.

   ```sh
   cd nexora
   python -m http.server 4173 --directory dist
   ```

6. Open [http://localhost:4173](http://localhost:4173). The local frontend uses the API at `http://localhost:4000`.

## Deployment

The repository includes [vercel.json](vercel.json), which configures the `dist` frontend and the `nexora-api` Express service. Add the required provider credentials as server-side Vercel environment variables before deploying.

## Repository layout

- `dist/` — static frontend
- `nexora-api/` — Express API, service modules, and environment example
- `vercel.json` — Vercel frontend and API routing configuration
