# Repocoy

[![Published with Repocoy](./.repocoy/verified-badge.svg)](https://ais-dev-tco4mu4ckogvs2iovjy2f5-743819806865.europe-west2.run.app/verify/Odum20/Repocoy-repocoy)

**Code stays Private, Work Goes Public.**

Repocoy helps developers and teams turn private GitHub repositories into standalone public project showcases without exposing source code, secrets, or changing the visibility of the original repository.

## License

Repocoy documentation and visual artifacts are provided under **All Rights Reserved**.

---

## Overview

Private projects often contain valuable documentation, architecture diagrams, benchmarks, and product screenshots worth sharing with recruiters, clients, or the developer community. Repocoy isolates source directories and internal configuration files while letting you curate approved docs and media into a separate public showcase repository.

---

## Core Features

### 1. Showcase Builder (`/builder`)
- **Three-Panel Curation Workspace:** Inspect the original repository tree, curate approved files (`README.md`, `LICENSE`, `CHANGELOG.md`, `CONTRIBUTING.md`, docs, screenshots, diagrams, and assets), and preview the final public layout side by side.
- **Asset Organization & Previews:** Preview Markdown and visual assets before selecting, filter by category, rename exported artifacts, and organize them into clean public folders.
- **Showcase README Generator:** Generate and customize a structured public `README.md` covering project overview, problem solved, key features, tech stack, visual previews, and license terms.

### 2. Pre-Publication Privacy Inspector (`/privacy`)
- **Multi-Layer Security Scanning:** Inspects generated `README.md`, `LICENSE`, filenames, paths, and file contents for `.env` files, API keys, tokens, credentials, private keys/certificates, database connection strings, internal endpoints, personal data, and accidentally selected source code.
- **Strict Publication Gates:** Blocks confirmed secrets or protected source files automatically, requires explicit confirmation for warning items, and supports inline redaction or safe replacement without modifying the original repository.

### 3. Dual-Mode Publishing Engine (`/publish`)
- **Live GitHub Mode:** When GitHub OAuth (`GITHUB_CLIENT_ID` & `GITHUB_CLIENT_SECRET`) is configured, Repocoy creates a new separate public repository under your account, uploads only the approved files and generated README, and leaves your private repository untouched.
- **Sandbox Simulation Mode:** When GitHub OAuth credentials are not yet configured, you can explore sample repositories, run real server-side Privacy Inspector checks, duplicate-name guards, and simulate publication workflows end to end.

### 4. Account & Workspace Sync (`/overview`, `/repositories`, `/showcases`, `/settings`)
- Server-side GitHub OAuth session handling (`repo`, `read:user`) with encrypted HTTP-only cookies keeping tokens out of browser storage.
- Local browser persistence (`localStorage` & `IndexedDB`) for workspace export defaults and in-progress showcase drafts, synced with GitHub repository manifests.

---

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, React Router, Lucide Icons
- **Backend:** Express (`server.ts`), `tsx`, GitHub REST & OAuth APIs
- **Auth & Persistence:** Server-side GitHub OAuth with encrypted HTTP-only session cookies, `localStorage` & `IndexedDB` draft storage

---

## Getting Started

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` and configure the variables you need:

```bash
# Hosted URL used for GitHub OAuth callbacks
APP_URL="http://localhost:3000"

# GitHub OAuth App credentials (https://github.com/settings/developers)
GITHUB_CLIENT_ID=""
GITHUB_CLIENT_SECRET=""
```

### 3. Run Development Server

```bash
npm run dev
```

The Express server and Vite middleware listen on port `3000` by default.

### 4. Type Check & Production Build

```bash
npm run lint
npm run build
```

---

## Security & Source Isolation Guarantees

- Source code directories and protected extensions are excluded from public export selection by default and blocked by the server-side Privacy Inspector.
- GitHub OAuth tokens are stored strictly in server-side sessions and are never sent to frontend code.
- Repocoy never modifies the contents or visibility of your original private repositories.
- Duplicate target repository checks and explicit final user confirmation are required before publication.
Repocoy documentation and visual artifacts are provided under **All Rights Reserved**.

---
_Curated via Repocoy Builder from private repository `Odum20/Repocoy`. Proprietary source code remains private and excluded._