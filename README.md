# Academic OS — Local-First Academic Performance Ecosystem

> **Status:** Active · Active Codebase **`v7.15.2+`** (*97+ tags · Dec 2026*) · Latest Public Binary Release **`v7.4.0`** (*20 GitHub Releases · Feb 2026*)
>
> **Your personal, local-first, AI-assisted academic command center.**

[![Public Release](https://img.shields.io/github/v/release/Ta-Pc/Academic-OS?label=public%20release&color=0284C7)](https://github.com/Ta-Pc/Academic-OS/releases)
[![Active Codebase](https://img.shields.io/badge/active%20codebase-v7.15.2-0F766E)](./CHANGELOG.md)
[![Downloads](https://img.shields.io/github/downloads/Ta-Pc/Academic-OS/total?color=0F766E)](https://github.com/Ta-Pc/Academic-OS/releases)
[![Platform](https://img.shields.io/badge/platform-Web%20%7C%20iOS%20%7C%20Android%20%7C%20Windows%20%7C%20macOS%20%7C%20Linux-1E293B)](https://academic-os.pages.dev)
[![License](https://img.shields.io/badge/license-Proprietary%20(Compiled%20Releases)-B45309)](./LICENCE)

**Academic OS** replaces brittle grade spreadsheets with a structured local-first analytics engine that answers three core questions in seconds: **what your workload is**, **how you are performing**, and **how to plan your next term** — while keeping your academic database on your own device and synced strictly to your own cloud storage.

Built and maintained by **[Sipho Zuma (`@Ta-Pc`)](https://github.com/Ta-Pc)** · Read the full engineering case study in **[PORTFOLIO.md](https://github.com/Ta-Pc/Ta-Pc/blob/main/PORTFOLIO.md#academic-os)**.

---

## Engineering Scale (`v7.15.2` Active Build)

| Metric | Verified Value |
| :--- | :--- |
| **Clean Source Code** | **~139.4k LOC** (`src/` 136,470 L / 605 files, `electron/` 2,256 L, `android/` 441 L, `ios/` 90 L, `scripts/` 162 L, `study_ai_bridge.py` 289 L — excl. generated CSS/build artifacts) |
| **Database Evolution** | **46 versioned SQLite migration files** (`001_base_baseline` → `047_clickup_assessment_semantics`; `006` intentionally omitted) |
| **Automated Testing** | **50 test files · 401 Vitest cases** (incl. ClickUP parser, Focus Launcher, Sheet `dvh` layout contract, OAuth/sync session, MCP E2E & `PendingAiMigrationService`) |
| **AI & Agent Surface** | **MCP Server (5 tools)** · **17 in-app Agent tool modules** · **`mlx-voice-kit` local sidecar** (`0 MB` idle VRAM) |
| **Release History** | **97 tags** in the active private codebase (`v0.9.2` → `v7.15.2`) · **20 public GitHub releases** (through `v7.4.0`) |

---

## Access & Public Binary Downloads

**[Open Web App (Instant Access)](https://academic-os.pages.dev)** · **[Browse All 20 Public Releases](https://github.com/Ta-Pc/Academic-OS/releases)**

| Platform | Runtime / Package | Public Release Distribution | Access |
| :--- | :--- | :--- | :--- |
| **Web (Browser / PWA)** | `React 19` + SQLite WASM (`sql.js`) | Live Web Deployment | [academic-os.pages.dev](https://academic-os.pages.dev) |
| **Android** | `Capacitor 8` Native + Widgets | `Academic-OS.apk` | [GitHub Releases](https://github.com/Ta-Pc/Academic-OS/releases) *(included in `v7.4.0`)* |
| **iOS** | `Capacitor 8` Native | `AcademicOS.ipa` | [GitHub Releases](https://github.com/Ta-Pc/Academic-OS/releases) *(available in `v7.2.1`)* |
| **Windows** | `Electron 36` Desktop | `Academic.OS.exe` | [GitHub Releases](https://github.com/Ta-Pc/Academic-OS/releases) *(available in `v7.2.1`)* |

> **Repository Scope & Licensing Note:** Public binary builds on GitHub Releases are currently published through **`v7.4.0`**, while active proprietary development continues at **`v7.15.2`** (documented in [`CHANGELOG.md`](./CHANGELOG.md)). This public repository hosts the **compiled binary release channel**, product documentation (`docs/`), changelog, architecture definition PDF (`ACADEMIC-OS_DEFINITION_DOCUMENT_v7_with_diagram.pdf`), legal/privacy notices (`LICENCE`, `PRIVACY.md`, `TERMS.md`), and legacy reference modules (`src/legacy/`). Source code remains proprietary under [`LICENCE`](./LICENCE).

---

## System Architecture (`v7.15.2`)

![Academic OS 4-Layer Architecture](./docs/assets/academic-os-architecture.png)

### Key Architectural Decisions

1. **Local-First SQLite Engine (`46` Migration Files, `001–047`)** — Executes directly in the browser/desktop via `SQLite WASM` (`sql.js 1.13.0`) and natively on mobile via `@capacitor-community/sqlite 7.0.2`. Schema changes evolve safely across **46 versioned migrations** (`001`–`047`, incl. raw `obtainedScore`/`maxScore`, `isNonGraded`, and `isConditional` ClickUP semantics) with atomic writes and zero mandatory multi-tenant backend.
2. **Causal Multi-Device Sync (HLC + Google Drive OAuth 2.0)** — Synchronizes state through the user's own Google Drive (`drive.appdata` / `drive.file`) using a **Hybrid Logical Clock (`HybridLogicalClock.ts`)** for causal ordering, cloud-sync overwrite protection, and cascading soft-delete integrity.
3. **Off-Main-Thread Analytics & Reactivity** — Moves heavy BI aggregation and analytics work into a dedicated **Web Worker (`analytics.worker.ts`)**, keeping UI interactions and live recalculations responsive alongside `hot-formula-parser` custom tiles.
4. **Human-in-the-Loop AI & MCP Governance** — Exposes a real **`@modelcontextprotocol/sdk 1.30.0` MCP Server** (stdio transport, **5 tools**: `query_database`, `propose_database_change`, `list_modules`, `get_assessments`, `find_duplicate_assessments`) plus **17 in-app Agent tool modules** guarded by `AgentSafetyGuard`. Automated proposals run inside a SQLite `SAVEPOINT` dry-run, compute entity-level diffs (`dataDiffJson`), roll back cleanly with zero direct mutations, and stage into `PendingAiMigrations` (`status = 'PENDING'`) for explicit human review.
5. **Local Study AI Sidecar & Obsidian Vault Bridge** — Desktop Electron builds integrate with the shared Apple Silicon **`mlx-voice-kit`** Unix-socket daemon (`Qwen3.5-9B-4bit`, prefix KV snapshot caching, bounded 45-token micro-thinking, `90s` idle-TTL → **`0 MB` GPU VRAM**; hybrid Apple Vision + `PaddleOCR-VL-1.6-4bit`; `Apple 3B` fallback) and a path-traversal-guarded **Obsidian Vault Bridge** (`electron/obsidianBridge.cts`) for inline slides, heading IDs, and AI chapter quizzes.
6. **Hardened Cross-Platform Packaging & Resilient Auth** — Desktop builds use `Electron 36` with RFC 8252 loopback OAuth (`127.0.0.1:<port>`), local refresh-token storage *(OS keychain `safeStorage` migration tracked on roadmap)*, and direct-from-device HTTPS Gemini BYOK (`@google/genai 1.43.0`). Web builds keep short-lived OAuth tokens strictly in tab-scoped `sessionStorage` with `TokenSessionManager.signOut()` cleanup & revocation. Mobile builds use `Capacitor 8` with **5 native Android home-screen widget classes** (`AcademicWidgetProvider`, `AcademicListWidgetProvider`, `WidgetRemoteViewsService`).

---

## Key Capabilities (`v7.4.0` → `v7.15.2`)

| Area | Capabilities |
| :--- | :--- |
| **Gradebook, Cross-Year & LMS Import** | Cross-year `2026–2027` academic cycles, breaks & active teaching weeks, **Zero-Key Paste from ClickUP / LMS**, raw `obtained/total` marks, `Ongoing / Non-graded` & `Conditional / Sick Test` semantics (`047`), unified `.xlsx`/`.csv` column-selectable export, and unified coursework-average vs. banked-points math. |
| **Focus Launcher & Study Pacer** | Theme-native Light/Dark Quick Study Launcher with searchable `Sheet` pickers, `Stopwatch | Focus Protocols`, unified `Log past time → ManualSessionModal` handoff, floating Mini Focus Timer pill, `dvh`-anchored mobile bottom sheets, and standalone web Focus + Streak card. |
| **AI, MCP & Agent Governance** | Built-in AI Advisor (with zero-key demo prompts & 5-step `Need Help?`), Smart Calendar extraction (PDF/image/text paste + `2026–2027`), stdio MCP Server (5 tools), 17 guarded Agent tool modules, and `SAVEPOINT` dry-run proposal review (`PendingAiMigrations`). |
| **Obsidian Study Hub & Local AI** | Path-guarded Obsidian Vault Bridge with inline slide rendering, Markdown heading IDs, AI chapter quiz extraction, review mode, cognitive-load pacing, and `mlx-voice-kit` offline study AI sidecar (`v7.15.x`). |
| **Practice Diagnostics & Exam Hierarchy** | Dedicated practice session deck, attempt review, lap timer, exam sections & topic hierarchy (`041`), and academic term breaks (`040`). |
| **Focus Reconciliation & BI Engine** | Lid-close/power-suspend auto-pause reconciliation, App Nap false-pause guard, Web Worker analytics, weekly BI snapshots (`043`), Global Study Effort & Assessment Outcomes cards, `hot-formula-parser`, and `exceljs` export. |
| **Sync, Notifications & Native Widgets** | Hybrid Logical Clock (`HLC`) sync with overwrite protection, iOS 30-day notification queue budgeting, 7-day daily summary pre-calculation, SQLite notification history, and native Android home-screen widgets. |
| **Rich Academic Editing** | `KaTeX` math rendering inside Markdown, `@monaco-editor/react`, drag-and-drop workflows (`@dnd-kit`), and Choice Hub CSV/AI data ingestion. |

---

## Screenshots

<div align="center">
  <img alt="Academic OS dashboard screenshot dark" src="https://github.com/user-attachments/assets/1e7e08a9-38ee-48ae-be99-1142866a1395" width="49%"/>
  <img alt="Academic OS Action Pane screenshot dark" src="https://github.com/user-attachments/assets/b6898097-8b6a-440d-8719-c7bbe674cd95" width="49%" />
</div>
<br>
<div align="center">
  <img alt="Analytics View 1" src="https://github.com/user-attachments/assets/5cdee4a4-c930-44ef-bfca-17c59efe0500" width="49%" />
  <img alt="Analytics View 2" src="https://github.com/user-attachments/assets/074daac8-51aa-4496-a54d-2383e67726d5" width="49%" />
</div>

---

## Installation (Public Binary Releases)

For step-by-step troubleshooting (including Android unknown-sources and Windows SmartScreen guidance), see the **[Full Installation Guide](./docs/instalation.md)**.

### Web / PWA (Recommended)
1. Visit **[academic-os.pages.dev](https://academic-os.pages.dev)** in any modern browser (Chrome, Edge, Safari, Firefox).
2. Optionally click **Install** (Chrome/Edge) or **Share → Add to Home Screen** (iOS Safari) to run it as an offline-capable PWA.
3. Data executes locally in your browser via SQLite WASM with optional Google Drive Cloud Sync.

### Android
1. Download **`Academic-OS.apk`** from the [Releases page](https://github.com/Ta-Pc/Academic-OS/releases) *(included in `v7.4.0`)*.
2. Install manually on your device (Android 8.0+ required).

### iOS
1. Download **`AcademicOS.ipa`** from the [Releases page](https://github.com/Ta-Pc/Academic-OS/releases) *(available in `v7.2.1`)*, or use the Web/PWA install path above.
2. Install via AltStore or Sideloadly (requires Developer Mode enabled on iOS 15+).

### Windows
1. Download **`Academic.OS.exe`** from the [Releases page](https://github.com/Ta-Pc/Academic-OS/releases) *(available in `v7.2.1`)*.
2. Follow the setup wizard (Windows 10/11).

---

## Verified Tech Stack (`v7.15.2`)

| Layer | Technologies |
| :--- | :--- |
| **UI & Frontend** | `React 19.1.1`, `TypeScript ~5.8.2`, `Vite 6.4.1`, `Tailwind CSS 3.4.3`, `react-router-dom 7.9.3`, `Framer Motion 12.26.0`, `Recharts 2.12.0`, `KaTeX 0.16.45`, `@monaco-editor/react 4.7.0` |
| **State & Validation** | `Zustand 5.0.8`, `TanStack Query 5.90.16`, `Immer 10.1.3`, `Zod 4.1.11` |
| **Storage, Sync & Compute** | `SQLite WASM` (`sql.js 1.13.0`), `@capacitor-community/sqlite 7.0.2`, `localforage`, **46 migrations (`001–047`)**, **Hybrid Logical Clock (`HLC`)**, `Google Drive API (OAuth 2.0)` + `sessionStorage` web auth, Web Worker analytics, `hot-formula-parser`, `exceljs` |
| **AI, MCP & Local Study Engine** | `@google/genai 1.43.0`, `@modelcontextprotocol/sdk 1.30.0` (5 tools), **17 Agent tool modules**, `SAVEPOINT` dry-run staging, `mlx-voice-kit` (`Qwen3.5-9B-4bit`, `90s` idle → `0 MB` VRAM), `obsidianBridge.cts` |
| **Packaging, Testing & CI/CD** | `Electron 36.3.2` (`electron-builder 26`), `Capacitor 8.0.0` (Android/iOS + 5 native Android widget classes), `Vitest 3.2.4` (**401 tests / 50 files**), `knip`, GitHub Actions (`ci.yml` on Node 22 + `ios-build.yml`) |

---

## Documentation & Legal

- **[Changelog (`v1.0.0` → `v7.15.2+`)](./CHANGELOG.md)** · **[User Guide](./docs/user-guide.md)** · **[Installation Guide](./docs/instalation.md)** · **[FAQ](./docs/faq.md)**
- **[System Definition Document (v7.15+ PDF — 35 pages, 8 vector UML/ERD/sequence diagrams)](./ACADEMIC-OS_DEFINITION_DOCUMENT_v7_with_diagram.pdf)**
- **[License (Proprietary — Personal Use of Compiled Releases)](./LICENCE)** · **[Privacy Policy](./PRIVACY.md)** · **[Terms of Use](./TERMS.md)**

---

## Contact & Author

- **Bug Reports & Feature Requests:** [Open a GitHub Issue](https://github.com/Ta-Pc/Academic-OS/issues)
- **Developer:** Sipho Zuma — [GitHub `@Ta-Pc`](https://github.com/Ta-Pc) · [Portfolio Case Study](https://github.com/Ta-Pc/Ta-Pc/blob/main/PORTFOLIO.md#academic-os) · [LinkedIn](https://www.linkedin.com/in/sipho-zuma-tapysics/)

---

© 2026 Sipho Zuma — All rights reserved.
