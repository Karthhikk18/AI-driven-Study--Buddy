# AI Study Buddy

AI Study Buddy is a full-stack learning application for organizing study material and using AI-assisted workflows to work with it. The repository includes a Python backend, a React/TypeScript frontend, document parsing and OCR modules, retrieval-related components, chat and quiz APIs, and analytics endpoints.

> **Project status:** In development. Feature availability depends on the current backend and frontend implementation and the configured AI provider credentials. Do not assume every interface or deployment configuration is production-ready.

## Implemented application areas

The codebase is organized around these areas:

- **Knowledge vault:** Document upload and document-management UI/API.
- **Document processing:** File parsing, OCR extraction, and preprocessing modules.
- **AI chat:** Chat API, LLM integration, prompt handling, and conversation memory modules.
- **Retrieval:** Chunking, embeddings, vector-store, and retriever modules.
- **Learning tools:** Quiz and analytics APIs, with frontend pages for flashcards, quizzes, mind maps, and study planning.
- **Frontend:** Dashboard, chat, knowledge vault, analytics, and study-tool pages.

The repository contains these components; exact behavior should be validated against the running application and configured services.

## Architecture

```mermaid
flowchart LR
    User --> Web[React + TypeScript Frontend]
    Web --> API[Python Backend API]
    API --> Docs[Document Processing and OCR]
    API --> RAG[Chunking, Embeddings and Retrieval]
    API --> LLM[Configured LLM Provider]
    API --> DB[(Application Database)]
    API --> Tools[Quiz and Analytics Modules]
```

## Technology stack

- **Backend:** Python
- **Frontend:** React, TypeScript, Vite, Tailwind CSS
- **AI providers:** Gemini and OpenAI integrations (API keys are optional for local setup but required for provider-backed responses)
- **Document processing:** PDF/PPTX parsing, image handling, OCR and preprocessing
- **Retrieval modules:** Chunking, embeddings, vector-store and retrieval components
- **Persistence:** Database modules included in the backend

See [backend/requirements.txt](backend/requirements.txt) and [frontend/package.json](frontend/package.json) for dependency definitions.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/Karthhikk18/AI-driven-Study--Buddy.git
cd AI-driven-Study--Buddy
```

### 2. Configure environment variables

Copy the example file and add your own credentials:

```bash
cp .env.example .env
```

Set the provider keys you intend to use. Generate a unique application secret for `SECRET_KEY`. Do not commit the populated `.env` file.

### 3. Start the backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies and start the backend entry point:

```bash
pip install -r requirements.txt
python app/server.py
```

### 4. Start the frontend

In a second terminal:

```bash
cd frontend
npm ci
npm run dev
```

Use the local URL printed by Vite. Configure the frontend API URL using the environment configuration expected by the frontend.

## Build the frontend

```bash
cd frontend
npm ci
npm run build
```

## Deployment configuration

Deployment configuration files are included for Vercel, Railway, and Render:

- [Vercel configuration](vercel.json)
- [Railway configuration](railway.toml)
- [Render blueprint](render.yaml)
- [Deployment workflow](.github/workflows/deploy.yml)

Review each platform's root directory, build command, start command, and environment variables before deploying. Deployment configuration in the repository does not by itself confirm that a live deployment is healthy.

## Security notes

- Keep `.env` and provider credentials out of version control.
- Use a unique, high-entropy `SECRET_KEY` in deployed environments.
- Restrict CORS origins to the actual frontend domains before production use.
- Review authentication and document-upload behavior before handling sensitive user files.

## License

MIT. See [LICENSE](LICENSE).
