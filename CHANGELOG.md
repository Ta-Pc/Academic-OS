# Changelog

All notable changes and architectural milestones for Academic OS are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **Distribution Note:** Public compiled binaries on GitHub Releases are published through **`v7.4.0`** (20 public releases). Milestones **`v7.12.x`–`v7.15.2`** summarize public-safe highlights from the active proprietary codebase (97 tags).

---

## [7.15.2] - 2026-11-24

### Changed
- **Unified Local Study AI Sidecar (`mlx-voice-kit`):** Migrated the desktop local AI sidecar to the shared Apple Silicon `mlx-voice-kit` Unix-socket daemon (`Qwen3.5-9B-4bit`) with prefix KV snapshot caching, bounded 45-token micro-thinking, hybrid Apple Vision + `PaddleOCR-VL-1.6-4bit` OCR, and a 90-second idle unload returning GPU VRAM to `0 MB`.
- Added blueprint and few-shot calibration support for local study workflows.

## [7.15.1] - 2026-11-23

### Added
- **Obsidian Study Hub & Quiz Mode:** Added inline Obsidian slide rendering, Markdown heading vault IDs, AI chapter quiz extraction (`ChapterQuizExtractor`), and dedicated quiz review mode.

### Fixed
- Added tail-retry rollback handling for batch indexing workflows.

## [7.15.0] - 2026-11-23

### Added
- **Content-Aware Study Pacer:** Added migration `046_content_aware_study_pacer` and manual semester mark override support (`045`).
- **Desktop Bridges:** Added path-traversal-guarded `obsidianBridge` and `studyAiSidecar` integration in Electron.
- **CI Quality Gate:** Added Node 22 CI workflow (`ci.yml`) running renderer and Electron main typechecks, production web build, Vitest suite (310 cases across 42 files), and `knip` dead-code verification alongside `ios-build.yml`.

### Changed
- Completed dead-code cleanup and BI card refinements.

## [7.14.24 - 7.14.54] - Aug–Oct 2026

### Added
- **Practice Attempt Review & Exam Hierarchy:** Added detailed practice attempt review, academic term breaks (`040`), exam sections and topic hierarchy (`041`), and weekly BI snapshots (`043`).

### Fixed
- Eliminated calculation reactivity lag (`0ms` update path) and hardened SQLite write atomicity.

## [7.14.0 - 7.14.7] - Aug 2026

### Added
- **Focus Reconciliation:** Added lid-close / power-suspend auto-pause reconciliation and macOS App Nap false-pause guard.
- **Practice Subsystem & BI Cards:** Added Practice diagnostics deck, lap timer, and Global Study Effort / Assessment Outcomes BI cards.

## [7.13.x] - Aug 2026

### Fixed
- **Sync Hardening & Term Scoping:** Added cloud-sync overwrite protection, Hybrid Logical Clock trigger repairs (`034_fix_sync_hlc_and_triggers`), `MigrationRunner` glob fix, and year-long / descendant term scoping.

## [7.12.x] - Aug 2026

### Changed
- **Notification Engine Overhaul:** Added queue budgeting (including iOS 30-day cap), foreground `appStateChange` sync, 7-day daily summary pre-calculation, and SQLite notification history persistence.

## [7.4.0] - 2026-02-28 *(Latest Public Binary Release)*

### Added
- **AI Advisor Suite:** Built-in AI chatbot for academic planning and prompt-based Smart Calendar extraction.
- **The Choice Hub:** Dual ingestion path supporting both AI-assisted extraction and manual CSV uploads with category and `Results (%)` detection.
- **Yearly Ecosystem:** Unified "Year Block" encapsulating semesters into a single yearly overview with second-level time precision.

### Changed
- Optimized sync bandwidth and resolved cascading soft-delete behavior for multi-device consistency.
- Refined mobile-first layout, navigation, and FAB positioning.

## [1.1.0] - 2025-07-28

### Added
- **About Feature:** A new "About" page has been added to the application, accessible from the main settings menu. It displays the application version, license information, and developer contact details.

## [1.0.0] - 2025-07-15

### Added
- Initial release of Academic OS.
- Core features including Dashboard, Module Management, and Assessment Tracking.
- Data import via CSV.
- Local, offline-first database storage.

[1.1.0]: https://github.com/Ta-Pc/Academic-OS/releases/tag/v1.1.0
[1.0.0]: https://github.com/Ta-Pc/Academic-OS/releases/tag/v1.0.0
