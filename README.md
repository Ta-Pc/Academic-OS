# Academic OS — Local-First Academic Performance Ecosystem

> **Status:** Active · Latest Release **`v7.4.0`** (*The AI & Ecosystem Update*, Feb 2026) · **20 GitHub Releases**
>
> **Your personal, local-first, AI-assisted academic command center.**

[![Version](https://img.shields.io/github/v/release/Ta-Pc/Academic-OS?label=latest%20version&color=0284C7)](https://github.com/Ta-Pc/Academic-OS/releases)
[![Downloads](https://img.shields.io/github/downloads/Ta-Pc/Academic-OS/total?color=0F766E)](https://github.com/Ta-Pc/Academic-OS/releases)
[![Platform](https://img.shields.io/badge/platform-Web%20%7C%20iOS%20%7C%20Android%20%7C%20Windows-1E293B)](https://academic-os.pages.dev)
[![License](https://img.shields.io/badge/license-Proprietary%20(Compiled%20Releases)-B45309)](./LICENCE)

**Academic OS** replaces brittle grade spreadsheets with a structured analytics engine that answers three core questions in seconds: **what your workload is**, **how you are performing**, and **how to plan your next term** — all while keeping your academic database local to your device.

Built and maintained by **[Sipho Zuma (`@Ta-Pc`)](https://github.com/Ta-Pc)** · Read the full engineering case study in **[PORTFOLIO.md](https://github.com/Ta-Pc/Ta-Pc/blob/main/PORTFOLIO.md#academic-os)**.

---

## Access & Downloads

**[Open Web App (Instant Access)](https://academic-os.pages.dev)** · **[Browse All 20 Releases](https://github.com/Ta-Pc/Academic-OS/releases)**

| Platform | Runtime / Package | Distribution | Access |
| :--- | :--- | :--- | :--- |
| **Web (Browser / PWA)** | SQLite WASM (`sql.js`) | Live (`v7.4.0`) | [academic-os.pages.dev](https://academic-os.pages.dev) |
| **Android** | Capacitor Native | `Academic-OS.apk` | [GitHub Releases](https://github.com/Ta-Pc/Academic-OS/releases) *(included in `v7.4.0`)* |
| **iOS** | Capacitor Native | `AcademicOS.ipa` | [GitHub Releases](https://github.com/Ta-Pc/Academic-OS/releases) *(available in `v7.2.1`)* |
| **Windows** | Electron Desktop | `Academic.OS.exe` | [GitHub Releases](https://github.com/Ta-Pc/Academic-OS/releases) *(available in `v7.2.1`)* |

> **Repository Scope Note:** This public repository hosts the **compiled binary release channel**, product documentation (`docs/`), architecture definition document (`ACADEMIC-OS_DEFINITION_DOCUMENT_v7_with_diagram.pdf`), legal/privacy notices (`LICENCE`, `PRIVACY.md`, `TERMS.md`), and legacy reference modules (`src/legacy/`). Source code is proprietary under [`LICENCE`](./LICENCE).

---

## System Architecture

![Academic OS 4-Layer Architecture](./docs/assets/academic-os-architecture.png)

### Key Architectural Decisions

1. **Local-First SQLite WASM (`sql.js`) Storage** — Runs directly in the browser and native shells without requiring a central application server. Reads stay fast and offline-capable, giving users full ownership of their academic database.
2. **User-Owned Cloud Sync (Google Drive OAuth 2.0)** — Syncs database/export state through the user's own Google Drive rather than a proprietary multi-tenant backend, engineered with optimized query patterns and cascading soft-delete integrity across devices.
3. **Human-in-the-Loop AI Governance (`SAVEPOINT` Dry-Run Layer)** — In the companion local AI workflow layer, automated schema/data proposals execute inside a SQLite `SAVEPOINT dry_run_sp`, capture pre/post entity snapshots to compute structured diffs (`dataDiffJson`), roll back cleanly with zero direct mutations to the live database, and stage proposals into `PendingAiMigrations` (`status = 'PENDING'`) for explicit user review before committing.
4. **Unified Cross-Platform Delivery** — One TypeScript/React/Vite frontend targets Web/PWA (`academic-os.pages.dev`), Desktop (`Electron`), and Mobile (`Capacitor`) via automated GitHub Actions release pipelines.

---

## Key Features (`v7.4.0`)

| Area | Capabilities |
| :--- | :--- |
| **AI Advisor Suite** | Built-in AI chatbot for tailored academic planning and prompt-based Smart Calendar extraction to generate schedules automatically. |
| **The Choice Hub** | Flexible ingestion allowing users to choose between AI-assisted data extraction or traditional manual CSV imports, with intelligent detection for `Results (%)` and assessment categories. |
| **Enhanced Sync Engine** | Reduced bandwidth and redundant queries, with resolved cascading soft-delete behavior for multi-device consistency. |
| **Yearly Ecosystem** | Unified "Year Block" encapsulating semesters into a single yearly overview, with second-level time precision for logging. |
| **Mobile-First UI** | Refined mobile navigation, floating action button (FAB) positioning, and clean header spacing across viewports. |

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

## Installation

For step-by-step troubleshooting (including Android unknown-sources and Windows SmartScreen guidance), see the **[Full Installation Guide](./docs/instalation.md)**.

### Web / PWA (Recommended)
1. Visit **[academic-os.pages.dev](https://academic-os.pages.dev)** in any modern browser (Chrome, Edge, Safari, Firefox).
2. Optionally click **Install** (Chrome/Edge) or **Share → Add to Home Screen** (iOS Safari) to run it as an offline-capable PWA.
3. Data executes locally in your browser via SQLite WASM with optional Google Drive Cloud Sync.

### Android
1. Download **`Academic-OS.apk`** from the [Releases page](https://github.com/Ta-Pc/Academic-OS/releases).
2. Install manually on your device (Android 8.0+ required).

### iOS
1. Download **`AcademicOS.ipa`** from the [Releases page](https://github.com/Ta-Pc/Academic-OS/releases) *(see `v7.2.1`)*, or use the Web/PWA install path above.
2. Install via AltStore or Sideloadly (requires Developer Mode enabled on iOS 15+).

### Windows
1. Download **`Academic.OS.exe`** from the [Releases page](https://github.com/Ta-Pc/Academic-OS/releases) *(see `v7.2.1`)*.
2. Follow the setup wizard (Windows 10/11).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Core Frontend** | React, Vite, TypeScript |
| **State & Server Cache** | Zustand, TanStack Query |
| **Local Database** | SQLite (WASM) via `sql.js` |
| **Intelligence** | Integrated LLM for AI Advisor & Smart Calendar extraction; companion `SAVEPOINT` dry-run proposal pipeline |
| **Cloud Sync** | Google Drive API (OAuth 2.0) |
| **Packaging & CI/CD** | Electron (Desktop), Capacitor (Mobile), GitHub Actions |

---

## Documentation & Legal

- **[User Guide](./docs/user-guide.md)** · **[Installation Guide](./docs/instalation.md)** · **[FAQ](./docs/faq.md)**
- **[Definition Document (v7 PDF)](./ACADEMIC-OS_DEFINITION_DOCUMENT_v7_with_diagram.pdf)** · **[Changelog](./CHANGELOG.md)**
- **[License (Proprietary — Personal Use of Compiled Releases)](./LICENCE)** · **[Privacy Policy](./PRIVACY.md)** · **[Terms of Use](./TERMS.md)**

---

## Contact & Author

- **Bug Reports & Feature Requests:** [Open a GitHub Issue](https://github.com/Ta-Pc/Academic-OS/issues)
- **Developer:** Sipho Zuma — [GitHub `@Ta-Pc`](https://github.com/Ta-Pc) · [Portfolio Case Study](https://github.com/Ta-Pc/Ta-Pc/blob/main/PORTFOLIO.md#academic-os) · [LinkedIn](https://www.linkedin.com/in/sipho-zuma-tapysics/)

---

© 2026 Sipho Zuma — All rights reserved.
