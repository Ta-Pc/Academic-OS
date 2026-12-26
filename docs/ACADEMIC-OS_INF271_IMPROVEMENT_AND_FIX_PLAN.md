# Academic-OS — INF 271 Improvement, Normalization, Live QA & Master Fix Plan

**Date:** 2026-12-21  
**Baseline Version:** `academic-os` v`7.15.2` (Local DB `schema_migrations` at `046`; source migrations `001`–`047`)  
**Standards Audited Against:** UP **INF 271 Reference Book** (Ch `00`–`10`, `08A`: Logical/Physical 3NF, Lecture 13 Referential Integrity, Step 3 HCI / Shneiderman's 8 Golden Rules / 5 UI Principles / CRAP, UP 5 Report Types, Use Case Scoping & Traceability)  
**Companion Artifacts:** 13 Editable `.drawio` Models (`docs/diagrams/01_`–`13_`) · Reference Book (`docs/ACADEMIC-OS_DEFINITION_DOCUMENT_v7.15.docx` & `.pdf`)  
**Verification Scope:**
- **Static & Read-Only DB Audit:** Full read-only audit of `src/` and `~/Library/Application Support/academic-os/academic_os_db.db` (`3,129,344` bytes, 53 user tables, last written `Dec 1 17:47` — zero writes performed).
- **Live Browser E2E Test:** Full interactive student QA run on `http://localhost:5173` (`Vite v6.4.1`, `1440×900` desktop + `390×844` mobile) across Subsystems `1.`–`6.` (`UC 1.1`–`UC 6.3`). Host origin verified clean (`http://localhost:5173`, zero blocked origins).

> [!IMPORTANT]
> **Guardrail Notice:** No application source files, migrations, or live SQLite records were modified to produce this document. Review and approve priority tiers (`P0`–`P4`) in §5 before implementation begins.

---

## Executive Summary & System Health Scorecard

Academic-OS already delivers remarkable offline-first breadth (SQLite WASM/Capacitor, ClickUP import, Practice Diagnostics, Focus Timer, HLC Sync, MCP safety gate). However, applying **INF 271 Systems Analysis & Design** rigor alongside **live student QA testing** reveals several **silent data-integrity bugs**, **normalization debts**, **destructive cascade risks**, and **high-impact UX/HCI breakdowns** that directly hurt real University of Pretoria (UP) students.

| INF 271 Audit Dimension | Grade | Key Evidence |
| :--- | :---: | :--- |
| **Live Runtime Reliability (`localhost:5173`)** | **C+** | `TermBreak` uncaught crash on empty input; Monaco CSP block breaks Custom Tile Formula Builder; `page.reload()` traps existing users in Onboarding; `ClickUpPasteImporter` tab-collapse shifts weights into grades; Focus custom-loop drops active module. |
| **Database Integrity & DDL (`F1`–`F13`)** | **C-** | Migration `047` unapplied on live DB (`046`); **23 orphaned `StudySession.focusLoopId` rows**; **11 unenforced logical FKs** (incl. Mig `037` regression dropping `StudySession.moduleId` FK); **0** `ON DELETE RESTRICT` rules across 54 FKs; `mcp-server.ts` broken SQL columns + composite-PK snapshot overwrite; `PendingAiMigrationService` TOCTOU + `diff.id` HLC bug. |
| **Normalization (1NF → 2NF → 3NF)** | **C** | **11 JSON-blob columns** (1NF violations, led by `Module.prerequisites`, `Module.grade_composition`, `FocusLoop.phases`, `StudySession.tags`); transitive `Assessment.moduleCode` copy; triple-column `semester_mark` / `calculated_current_semester_grade` / `semesterMarkOverride` overlap; `moduleId` vs `moduleOfferingId` naming drift. |
| **Use Case Granularity & Student Pain Points** | **B-** | `Module.prerequisites` only blocks deletes (zero forward eligibility / graduation-delay simulation); no unified **Internal Exception Report** (`weight != 100%`, DQ false-positive bug); `wastedDurationMinutes` never feeds risk/priority; `PriorityEngine` returns `0` for `Overdue` assessments; weak practice topics never queue into Focus Launcher; `UC 1.5`, `UC 3.1`, `UC 5.3` are overloaded. |
| **HCI Ergonomics & Responsive UI** | **C+** | Dev Time Controller & TanStack Devtools occlude primary CTAs; semi-transparent toasts & modals (`AiReviewModal`, `Academic Calendar`, `Notifications`) cause severe text bleed-through; `Export Gradebook` sheet clips offscreen; inconsistent raw-score (`35/50`) & weight-cap validation; pluralization typos (`"0 mod s"`, `"0 proposal s"`, `"Fill from 1 Topics"`). |

### Top 10 Student-Impact Priorities
1. **Fix `ClickUpPasteImporter` consecutive-tab collapse** (corrupts ungraded weights into `Result (%)` and marks `Upcoming` as `Graded`) + enforce `0–100%` weight cap in `Edit Assessment` and `obtainedScore <= maxScore`.
2. **Fix `AcademicSummaryCalculator` DQ false-positive bug** (currently ignores `Waiting for Grading` weight) and **`PriorityEngine` `Overdue = 0` bug** (hides missed deadlines from Action Center).
3. **Fix `page.reload()` Onboarding Trap** so returning students resume their existing database without facing a destructive `"Start Fresh"` dialog.
4. **Fix `TermBreak` silent-save drop & empty-name crash**, plus **Focus Custom Loop dropping active module** & `"Discard & Exit"` failing to close.
5. **Fix `mcp-server.ts` (`F3` SQL column names + composite-PK `getSnapshot()` overwrite)** and **`PendingAiMigrationService` (`F4` `diff.entityId` + TOCTOU transaction lock + table whitelist + missing entity invalidations)**.
6. **Fix `CloudSyncService` (`F5` `'ops_streak'` typo + 9 missing core/feature tables)** — right now `TermBreak`, `TermClosure`, `TileHistory`, `focus_session_slots`, `practice_sections`, `practice_question_topics`, `module_vault_links`, `bi_weekly_snapshots`, and `weekly_coverage_snapshots` are **never synced**.
7. **Apply Migration `047` + restore `StudySession.moduleId` FK + clean 23 live `focusLoopId` orphans** (and add the 10 remaining unenforced FKs + `CHECK` on `PendingAiMigrations.status`).
8. **Fix Custom Tile Formula Builder CSP failure** (bundle Monaco locally or replace CDN loader with local CodeMirror/textarea fallback — CSP blocks `cdn.jsdelivr.net`).
9. **Add Lecture 13 `D:R` (`ON DELETE RESTRICT`) / full cascade-impact counts** on Delete Degree / Term / Module / Offering so students cannot silently wipe multi-year history.
10. **Build the missing student pain-point capabilities:** Prerequisite & Graduation-Delay Simulator (`UC 2.5`), unified **Internal Exception Report** (`UC 3.5`), Study-Effort vs Grade-Risk Warning (`UC 4.5`), and Weak-Topic Focus Queue (`UC 5.5`).

---

## Part 1 — Verified DDL & Codebase Findings (`F1`–`F13` + New Bugs)

### 1.1 Original `F1`–`F13` Audit (Line-Number Verified)

| ID | Sev | Location | Exact Root Cause | Student / System Impact | Required Fix |
| :---: | :---: | :--- | :--- | :--- | :--- |
| **F1** | **HIGH** | `MigrationRunner.ts:26-28,41-52,171-197`; `BootOrchestrator.ts:136`; `migrations/047_clickup_assessment_semantics.ts:22-27` | `047` **IS** properly auto-registered via `import.meta.glob('./migrations/[0-9][0-9][0-9]_*.ts', { eager: true })` (46 files; `006` skipped) and bundled in `dist/assets/index-7mAFbUl0.js:2845`. Live DB was last modified `Dec 1 17:47`, before `047` was written (`Dec 21 08:36`), so `schema_migrations` ends at `046` and `Assessment` lacks `obtainedScore`, `maxScore`, `isNonGraded`, `isConditional`. | `ModuleCalculator.ts` & `clickUpParser.ts` expect Mig `047` columns; booting an outdated DB without running `047` drops raw-score & conditional semantics. | Boot updated Desktop/Electron app (cache key `migration_cache_count` bumps `45`→`46` automatically). Add startup schema assertion checking `PRAGMA table_info(Assessment)` after migrations. |
| **F2** | **HIGH** | Live DB (53 user tables); `OpsRepository.ts`; `OpsSlotRepository.ts`; `OpsReplRepository.ts`; `src/mcp-server.ts:561-571` | 20 `ops_*` tables exist: **3 ACTIVE** (`ops_xp_events` [93 rows], `ops_streaks` [1 row], `ops_advisor_session_configs` [0]), **12 PARTIAL/LEGACY** (`ops_missions` [2], `ops_plans` [1], `ops_session_slots`, `ops_ghost_data`, `ops_mission_logs`, `ops_pending_actions`, `ops_debt_logs`, `ops_lockin_records`, `ops_override_log`, `ops_push_log`, `ops_repl_sessions` [1], `ops_repl_beats` [12]), **5 DEAD** (`ops_repl_beat_attempts`, `ops_repl_replays`, `ops_repl_replay_attempts`, `ops_repl_bossfight_attempts`, `ops_repl_high_scores` — repo-only, 0 UI callers). `CloudSyncService.getLocalData()` **never** reads any `ops_*` table; `mcp-server.ts:getSnapshot()` runs `SELECT *` on **all 52** non-`PendingAiMigrations` tables (incl. all 20 `ops_*` + `schema_migrations`). | Bloated MCP dry-run snapshots, slower `propose_database_change` diffs, maintenance noise. | Archive/drop 5 dead `ops_repl_*` tables (`P4`), keep 3 active tables, restrict `mcp-server.ts:getSnapshot()` to affected/domain tables (excluding `schema_migrations` & dead `ops_*`). |
| **F3** | **HIGH** | `src/mcp-server.ts:748-749,768,778` (+ `715`) | `get_assessments` reads `row.name`/`row.type` (both `undefined` in `summaryOnly`). `find_duplicate_assessments` runs `SELECT moduleOfferingId, name, type ... GROUP BY moduleOfferingId, name, type` → SQLite throws `no such column: name`. Actual columns are `assessmentName`, `assessmentType`. Also `list_modules` (`line 715`) uses `WHERE deletedAt IS NULL`, missing `OR deletedAt = ''`. | MCP duplicate detection completely crashes; MCP assessment summaries drop names & types. | Replace `name`/`type` with `assessmentName`/`assessmentType` and match soft-delete predicate `(deletedAt IS NULL OR deletedAt = '')`. |
| **F4** | **HIGH** | `src/application/services/PendingAiMigrationService.ts:143-150,166-197,242-314`; `src/mcp-server.ts:31-36,651,658,674` | **4 stacked bugs:** (1) `mcp-server.ts` emits `{ entity, entityId, action, changes }` while `approveMigration()` checks `diff.id` (`undefined`), silently skipping `hlc`/`updatedAt` stamping; (2) **TOCTOU race:** `findById()`/`isPending()` run *outside* `unitOfWork.execute()`; (3) **SQL identifier interpolation:** `${table}` injected directly into `PRAGMA table_info(${table})` & `UPDATE ${table}` with no whitelist; (4) `catch {}` swallows errors silently, and `tableToEntityMap` omits 13 tables (`TermBreak`, `topic_buckets`, `practice_*`, `module_vault_links`, `study_section_progress`, `bi_weekly_snapshots`, `weekly_coverage_snapshots`, `focus_session_slots`). | Approved MCP proposals fail to sync across devices (no HLC bump), risk double-execution on double-click, and leave stale UI caches. | Check `const entityId = diff.entityId ?? diff.id`; move `status = 'PENDING'` guard inside `unitOfWork.execute()` (`UPDATE ... WHERE id=? AND status='PENDING'`); validate `tableName` against explicit whitelist; log catch errors; complete `tableToEntityMap`. |
| **F5** | **MEDIUM** | `src/application/services/CloudSyncService.ts:29-56,445-611` | `SYNCABLE_TABLE_NAMES` line 48 spells `'ops_streak'` (singular) vs SQLite `'ops_streaks'` (plural). Lines 45–49 list 5 dead `ops_*` tables never queried in `getLocalData()`. **9 real feature tables are completely MISSING** from both `SYNCABLE_TABLE_NAMES` and `getLocalData()`: `TermBreak`, `TermClosure`, `TileHistory`, `focus_session_slots`, `practice_sections`, `practice_question_topics`, `module_vault_links`, `bi_weekly_snapshots`, `weekly_coverage_snapshots`. | Cross-device Google Drive sync silently loses term breaks, term closures, tile history, paused focus slots, practice sections/topics, vault links, and BI snapshots. | Fix `'ops_streaks'` typo (or drop unused `ops_*` entries from whitelist), and wire all 9 missing tables into `SYNCABLE_TABLE_NAMES`, `getLocalData()`, HLC merge, and `SyncSchemas.ts`. |
| **F6** | **MEDIUM** | `migrations/032_pending_ai_migrations.ts:21` | `PendingAiMigrations.status` is `TEXT DEFAULT 'PENDING'` — **no `NOT NULL`, no `CHECK`**. Only TypeScript enforces `'PENDING' \| 'ACCEPTED' \| 'REJECTED'`. | Invalid status strings can enter review queue via raw SQL or MCP. | Rebuild with `status TEXT NOT NULL DEFAULT 'PENDING' CHECK(status IN ('PENDING','ACCEPTED','REJECTED'))` (see Mig `049`). |
| **F7** | **MEDIUM** | `migrations/001_base_baseline.ts:187`, `003:25,94`, `012:27`, `039:15`; 8+ code files | DDL `CHECK` still allows legacy `'Submitted'` even though Mig `039` unified rows to `'Waiting for Grading'`. Active callers still check `'Submitted'`: `ModuleCalculator.ts:84,225,331`, `AssessmentStatusSyncService.ts:159`, `PriorityNotificationService.ts:373`, `assessmentStatus.ts:18`, `DataIntegrityService.ts:329`, `backupSchema.ts:167`, `SyncSchemas.ts:62`, `AssignmentsPanel.tsx:279,353`, `ImportCsvStep.utils.ts:202`. | Dual-enum ambiguity across analytics, sync schemas, and UI filters. | Keep `'Submitted'` mapped in import normalization only (`clickUpParser` / CSV import), remove from active code paths, tighten DDL `CHECK` once old backups migrate. |
| **F8** | **MEDIUM** | `migrations/037_relax_study_session_category.ts:16-62`; `033_focus_session_slots.ts:19-20` | `StudySession` has **no `status` column** — only finished/logged rows persist; live timer states live in Zustand `TimerStatus`, paused slots in `focus_session_slots.status` (`'slotted'`, `'resumed'`, `'completed'`, `'expired'`). | In-flight or discarded sessions are invisible to DB queries and crash recovery audits. | Optionally add `status TEXT NOT NULL DEFAULT 'completed' CHECK(status IN ('completed','discarded','interrupted'))` if crash/audit logging is desired; keep transient ticks in Zustand. |
| **F9** | **MEDIUM** | `pragma_foreign_key_list` (11 unenforced refs) | **11 logical FKs lack SQLite DDL constraints:** (1) `StudySession.moduleId` (**REGRESSION:** `008:52` had the FK, `037:60-61` accidentally dropped it — causing `038` cleanup!); (2) `StudySession.focusLoopId` (**23 live orphaned rows right now!**); (3) `module_vault_links.moduleOfferingId`; (4) `study_section_progress.moduleOfferingId`; (5) `bi_weekly_snapshots.moduleOfferingId`; (6) `bi_weekly_snapshots.termId`; (7) `weekly_coverage_snapshots.moduleOfferingId`; (8–10) `focus_session_slots.(moduleOfferingId, assessmentId, taskId)`; (11) `Notification.relatedEntityId` (polymorphic). | Referential integrity violations occur silently; 23 live `StudySession` rows point to deleted `FocusLoop` IDs. | Clean 23 orphaned `focusLoopId` values → `NULL`, then restore/add all 10 non-polymorphic DDL FKs in Mig `049` (leave `Notification.relatedEntityId` polymorphic with trigger or app validation). |
| **F10** | **LOW** | All 54 declared FKs (`pragma_foreign_key_list`) | **Zero `ON DELETE RESTRICT` (`D:R`)** rules exist anywhere in the DB. Every FK uses `CASCADE`, `SET NULL`, or `NO ACTION` (4 `ops_repl_*` tables). | Single `DELETE` on `Degree`/`AcademicTerm`/`Module`/`ModuleOffering` silently wipes multi-year student records. | Change master→history FKs to `ON DELETE RESTRICT` (`D:R`) in Mig `049` + enforce soft-delete/archive workflows (see §2.3). |
| **F11** | **LOW** | `electron/main.cts:1007-1084` | `secure-tokens.json` in `userData` stores Google OAuth tokens using **Base64 encoding** (`Buffer.from(token,'utf-8').toString('base64')`), NOT OS Keychain / `electron.safeStorage`. | Any local process/backup reading `userData` can trivially decode Google refresh/access tokens. | Migrate desktop token persistence to `electron.safeStorage.encryptString()`/`decryptString()` with graceful one-time migration from Base64 JSON (`P4`). |
| **F12** | **LOW** | `AcademicInfo` DDL; `CloudSyncService.ts:618-625`; `ModuleExam` partial UQ | `AcademicInfo` lacks `createdAt`, `updatedAt`, `deletedAt` (`CloudSyncService` injects `1970-01-01` epoch sentinel). Partial unique indexes `idx_module_exam_offering_active`, `idx_module_code_active`, `idx_tile_name_active` check `WHERE deletedAt IS NULL OR deletedAt = ''`. | Inconsistent audit/HLC columns; raw SQL queries checking only `deletedAt IS NULL` miss empty-string tombstones. | Add `createdAt`, `updatedAt`, `deletedAt` to `AcademicInfo` (or document immutable singleton exception) and standardize tombstone predicate helper. |
| **F13** | **LOW** | `ModuleOffering`, `Assessment`, `Task`, `Tile`, `bi_weekly_snapshots` | Intentional read-cache / denormalized columns (`calculated_current_semester_grade`, `calculated_final_grade`, `semester_mark`, `calculated_weekly_time_spent`, `Assessment.moduleCode`, `Assessment.calculated_time_spent`, `Task.calculated_time_spent`, `Tile.calculated_*`, `bi_weekly_snapshots.moduleCode`). | Risk of stale cached marks if mutations forget recalculation; `Assessment.moduleCode` risks 3NF drift. | Replace `Assessment.moduleCode` with `JOIN` / SQLite `VIEW`; document remaining `calculated_*` caches as explicit materialized read-caches with single write-owner hooks; keep `bi_weekly_snapshots.moduleCode` as intentional historical snapshot. |

### 1.2 Additional High-Severity Codebase Bugs Discovered During Audit

| ID | Sev | Location | Bug Description & Student Impact |
| :---: | :---: | :--- | :--- |
| **B1** | **HIGH** | `src/mcp-server.ts:574-603` | `getSnapshot()` captures **only the first PK column** (`!foundPk`) for composite-PK tables (`TermClosure(ancestorId, descendantId)`, `practice_question_topics(questionId, topicBucketId)`), causing silent row overwrites in pre/post dry-run diff maps! |
| **B2** | **HIGH** | `src/core/analytics/calculators/AcademicSummaryCalculator.ts:124,396` | `cwWeightLeft = calculatePlannedRemainingWeight()` ignores **`Waiting for Grading`** (`calculatePendingWeight`) and **`Unplanned`** (`calculateUnplannedWeight`) weights. Students who already submitted major assignments/tests awaiting marks can be **falsely flagged `DQ'd` / `Exam Access Restricted`!** |
| **B3** | **HIGH** | `src/core/analytics/PriorityEngine.ts:61,209` | Returns priority score **`0`** for **`Overdue`** assessments, hiding missed deadlines from the Action Center when students need rescue actions most. |
| **B4** | **HIGH** | `src/presentation/components/settings/ai-import/ClickUpPasteImporter.tsx:48-54,186-255` | `buildImportId()` uses `${offeringId}-${type}-${name}` slug (collides on similar names / duplicates UUID rows on re-import). `handleImport()` skips `obtainedScore <= maxScore` and `0 <= weight <= 100` validation. **Confirmed live (`UC 3.1`):** consecutive tabs (`\t\t`) collapse, shifting `30%`/`40%` weights into `Result (%)`! |
| **B5** | **MEDIUM** | `src/core/analytics/calculators/ModuleCalculator.ts:113-116,120-128` | `calculateRawSemesterMark()` filters `!a.isNonGraded` but **omits `!this.isExcludedFromWeight(a)`**, allowing unwritten `isConditional` (Sick Test) rows to skew raw semester mark. `calculateCurrentSemesterGrade()` returns banked final points instead of %, silently bypassing `semesterMarkOverride` on lines `120-124`. |
| **B6** | **MEDIUM** | `src/infrastructure/services/ExcelBridgeService.ts:181-208,242` | Excel `SUM` formulas do **not** exclude `isNonGraded`/`isConditional` assessments; sheet protection password is hardcoded `'academic-os'`. |
| **B7** | **MEDIUM** | `src/presentation/components/settings/CreditsReportTab.tsx:212` | `termGpa` on `YearStats` is a hardcoded placeholder **`0`** — never calculated. |
| **B8** | **MEDIUM** | `ManageArchivedModulesPage.tsx:115` | Filters `allAssessments.filter(a => a.moduleCode === code)` instead of `a.moduleOfferingId`, leaking assessments across repeated offerings (e.g., `STK 220` 2026 vs 2027!). |
| **B9** | **LOW** | Live DB `Degree` vs `AcademicTerm` | Live DB has **`0` rows in `Degree`** while `AcademicTerm` has `23` rows with nullable `degreeId`. Credit/graduation reports should handle missing `Degree` row explicitly and guide creation. |

### 1.3 Live `localhost:5173` Runtime Bugs Discovered in QA

| ID | Sev | Route / UC | Exact Error / Symptom Observed |
| :---: | :---: | :--- | :--- |
| **R1** | **CRITICAL** | Onboarding / Reload (`UC 1.1`) | `page.reload()` traps existing users back on Slide 1 of Onboarding with **no `"Resume Existing Data"`** option (`"Start Fresh"` warns it permanently wipes local data). |
| **R2** | **CRITICAL** | Settings → Calendar (`UC 2.2`) | Clearing `Break Name` input throws **`Uncaught Error: TermBreak: breakName is required`** (`TermBreak.ts:5`); adding a valid break (`April Recess`, Apr 6–10) and clicking `Save Calendar` shows `"Calendar saved successfully!"` yet **silently drops the break**. |
| **R3** | **CRITICAL** | `ClickUpPasteImporter` (`UC 3.1`) | Consecutive `\t\t` tabs on rows with empty scores (`Semester Test 2\tUpcoming\t\t30%\t2026-04-20`) collapse columns — shifting `30%`/`40%` weights into `Result (%)`, setting `Weight = 0%`, and rewriting `Upcoming` → `Graded`! |
| **R4** | **CRITICAL** | Focus Custom Flow (`UC 4.1`/`4.4`) | Launching via `Create Custom Focus Flow → Save & Start` drops the active module, then blocks completion with `"Missing Module: Cannot save session without an active module."` (with no module selector in sheet). `"Discard & Exit"` resets elapsed time to `0s` without closing the dialog. |
| **R5** | **HIGH** | Tile Formula Builder (`UC 5.4`) | CSP blocks `https://cdn.jsdelivr.net/npm/monaco-editor@0.55.1/min/vs/loader.js` (`net::ERR_FAILED`), throwing `Monaco initialization: error: [object Event]` + `ErrorHandler.ts:31,33` uncaught errors, leaving Formula Logic stuck on `"Loading..."` and `Save Tile` disabled. |
| **R6** | **HIGH** | Startup Hydration (`UC 1.1`) | 3× `DatabaseError` querying `Notification` table (`NotificationService.ts:483, 743, 729`) on initial web load. |
| **R7** | **MEDIUM** | `ModuleExam` (`UC 3.3`) | Duplicate React key `'exam-offering-INF 271-...'`, double-listed `Final Exam` in Category Details, and contradictory `LATE TODAY` + `Upcoming` badges on the same row. |
| **R8** | **MEDIUM** | `Edit Assessment` (`UC 3.2`) | `New Assessment` warns when coursework exceeds bucket cap (`160% > 50%`), but `Edit Assessment` silently allows saving `Weight = 90%` (`160%` total) with **zero warning**. Controlled/uncontrolled input React warnings on `Weight`/`Final Grade`. Inline edit ignores `35/50` silently (while modal converts `35/50` → `70.0%`). |
| **R9** | **MEDIUM** | `Log Study Session` (`UC 4.2`) | Wasted Time input accepts `-5` and `60 > 45m` without inline validation (clamps silently); modal stays open after save and renders duplicate Save buttons. |
| **R10** | **MEDIUM** | `New Task` (`UC 4.3`) | Form displays `60m` default effort but saves `45m`; linked task silently inherits assessment's overdue date; **no task Delete button** in Task Details or Action Center Backlog; module picker can stack a `New Module` drawer. |
| **R11** | **LOW** | `SystemSettings` / `UC 1.2, 1.4` | `Focus XP Earning Rate` radio click didn't update selection; `Profile & Degree` shows enabled `"Connect Google Drive"` and `"Cloud Sync Recommended"` toasts on web builds where Drive Sync is unavailable. |
| **R12** | **LOW** | `STK 220` / `Summary` / `Practice` | `STK 220` Study Pacer shows global `40m/89%` instead of module-specific stats and `"1 late"` + `"All caught up!"` simultaneously; Practice Diagnostics flashes `"null Details"`; `Get Started` checklist leaves `"Schedule Final Exam"` unchecked after scheduling one; `Academic Summary` GPA modal ignores `Escape`. |

---

## Part 2 — INF 271 Entity Normalization & Referential Integrity Redesign

### 2.1 1NF Fixes — Eliminating Multi-Valued JSON Blobs
Per INF 271 **Lecture 07** (*First Normal Form: atomic scalar values, no repeating groups*), 10 mutable JSON-blob columns violate 1NF (`PendingAiMigrations.dataDiffJson` is an acceptable immutable audit payload). Prioritize decomposing the **4 high-value domain blobs** first (low-to-medium blast radius):

| Priority | Current JSON Blob | Proposed Normalized Table(s) | Key Callsites Affected | Student Value Unlocked |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `Module.prerequisites` (`TEXT` JSON `string[]`) | **`module_prerequisites`** `(moduleId PK,FK1, prereqModuleId PK,FK2, ruleType CHECK('hard','coreq','recommended'), minMark REAL)` | Only **3 UI reads** (`Dashboard.tsx:739`, `ModuleDetailsPage.tsx:433`, `ManageArchivedModulesPage.tsx:106`) + `Module.ts`, `ModuleRepository.ts`, `ModuleMapper.ts` | Enables real **SQL prerequisite graph traversal**, automatic graduation-delay alerts, and `UC 2.5`! |
| **2** | `FocusLoop.phases` (`TEXT` JSON `Phase[]`) | **`focus_loop_phases`** `(id PK, focusLoopId FK D:C, sortOrder INT, phaseType CHECK('focus','break','review'), durationMinutes INT, label TEXT)` | `FocusLoop.ts`, `focusTimerStore.ts`, `FocusSlotService.ts`, `TimerTools.ts` | Per-phase analytics, reusable templates, eliminates corrupt JSON saves. |
| **3** | `module_vault_links.speedByTypeJson` (`TEXT` JSON map) | **`vault_reading_speeds`** `(moduleOfferingId PK,FK1, contentType PK, minutesPerClu REAL)` | **1 repo only** (`StudyPacerRepository.ts:48,139,145`) | Direct SQL calibration queries per note type (`concept`, `worked_example`, `past_paper`). |
| **4** | `study_section_progress.extractChecklistJson` | **`study_section_checklist_items`** `(id PK, sectionProgressId FK D:C, itemText TEXT, isDone INT, sortOrder INT)` | **1 repo only** (`StudyPacerRepository.ts:81,235,259,326`) | Queryable incomplete study-check items across exams for `UC 5.5`. |
| **5** *(defer)* | `Module.grade_composition` (`TEXT` JSON) | **`module_grading_rules`** `(moduleId PK,FK, courseworkSplitPct REAL, examSplitPct REAL, entranceReqPct REAL, passMarkPct REAL, subminimumPct REAL, formulaType TEXT)` + **`module_dynamic_weight_ratios`** | High blast radius (`ModuleCalculator.ts` ×11 sites, `AnalyticsEngine`, `MilestoneCalculator`) — keep JSON mirrored during transition phase | Enables SQL-level exception queries (`UC 3.5`) for missing exam splits & dynamic weighting. |
| **6** *(defer)* | `StudySession.tags`, `Tile.displayFormat`, `Tile.colorThresholds`, `SystemSettings.notifications`, `Notification.actionData` | Junctions (`study_session_tags`, `tile_color_thresholds`) or typed columns (`Tile.prefix`, `Tile.decimals`) | Multiple UI/mapper files; low urgency compared to items `1–4` | Full 1NF compliance across BI & reporting tables. |

### 2.2 2NF & 3NF Fixes + Naming Consistency
1. **Remove transitive `Assessment.moduleCode` (3NF violation, `Lec 07 S17`):**
   - `Assessment.moduleCode` is transitively determined by `Assessment.moduleOfferingId → ModuleOffering.moduleId → Module.moduleCode`. Eliminates `MODULE_CODE_CACHE` sync hazards in `AssessmentRepository.ts:128-139, 273-285`.
   - Expose `moduleCode` transparently via a read-only SQLite **`VIEW v_assessments_full`** (`JOIN ModuleOffering JOIN Module`).
   - Keep `bi_weekly_snapshots.moduleCode` **intentionally** as a point-in-time historical snapshot (INF 271 historical-price exception, `Lec 07 S19`).
2. **Reconcile `ModuleOffering` triple-mark overlap:**
   - Document & rename semantically (in code DTOs + future Mig `050`):
     - `semesterMarkOverride` = **raw student input** (nullable override, user sovereign).
     - `calculated_current_semester_grade` = **banked weighted points toward 100% final mark** *(read-cache)*.
     - `semester_mark` = **coursework percentage out of 100%** *(read-cache, strictly excluding `isNonGraded` & `isConditional` unless graded!)*.
   - Update `ModuleCalculator.calculateCurrentSemesterGrade()` so `semesterMarkOverride` consistently flows through both raw percentage and banked points.
3. **Standardize FK Naming Drift (`moduleId` → `moduleOfferingId`):**
   - Both **`Task.moduleId`** and **`StudySession.moduleId`** actually reference **`ModuleOffering.id`** (NOT `Module.id` — the confusion directly caused the Mig `038` data-corruption repair!). Rename via view/migration alias to `moduleOfferingId` so every child table in the DB uses one unambiguous FK name.
4. **Fix Cross-Offering Leakage:** Update `ManageArchivedModulesPage.tsx:115` to filter by `a.moduleOfferingId === offering.id` instead of `a.moduleCode === code`.

### 2.3 Lecture 13 Referential Integrity Redesign (`D:none` / `D:R` / `D:C` / `D:SN`)

> **INF 271 Rule (`Ch 05 §3`):** Never use `D:NR`. Place `D:none` on the **parent (`1`) side**, and strictly **`D:R` (`RESTRICT`)**, **`D:C` (`CASCADE`)**, or **`D:SN` (`SET NULL` on nullable FK only)** on the **child (`M`) side**.

| Relationship | Current DDL | Risk Assessment | Target INF 271 Rule |
| :--- | :---: | :--- | :---: |
| `Degree 1 ──< AcademicTerm.degreeId` | `D:C` | **DANGEROUS** — 1 delete wipes multi-year history | **`D:R`** + soft-delete archive |
| `AcademicTerm 1 ──< AcademicTerm.parentTermId` | `D:C` | **DANGEROUS** — deleting a Year wipes Semesters | **`D:R`** (must archive/remove children first) |
| `AcademicTerm 1 ──< ModuleOffering.anchorTermId` | `D:C` | **DANGEROUS** — wipes all modules & grades in term | **`D:R`** |
| `Module 1 ──< ModuleOffering.moduleId` | `D:C` | **DANGEROUS** — wipes repeat offerings (`STK 220`) | **`D:R`** |
| `ModuleOffering 1 ──< Assessment.moduleOfferingId` | `D:C` | **DANGEROUS** — silent gradebook wipe | **`D:R`** (explicit cascade confirm only via soft-delete) |
| `ModuleOffering 1 ──< ModuleExam.moduleOfferingId` | `D:C` | **DANGEROUS** — wipes exam mark/venue | **`D:R`** |
| `ModuleOffering 1 ──< Task.moduleId` *(→ `moduleOfferingId`)* | `D:C` | **DANGEROUS** — wipes task history | **`D:R`** |
| `ModuleOffering 1 ──< StudySession.moduleId` *(→ `moduleOfferingId`)* | **NO FK (`F9`)** | **REGRESSION** (Mig `037` dropped FK!) | Restore FK with **`D:R`** |
| `ModuleOffering 1 ──< practice_tests / topic_buckets` | `D:C` | **DANGEROUS** — wipes past-paper history | **`D:R`** |
| `practice_tests 1 ──< practice_attempts` | `D:C` | **DANGEROUS** — wipes timed exam attempts | **`D:R`** |
| `practice_questions 1 ──< question_attempt_metrics` | `D:C` | **DANGEROUS** — wipes per-question lap metrics | **`D:R`** |
| `topic_buckets 1 ──< practice_questions.topicBucketId` | `D:C` | **DANGEROUS** — deleting topic wipes questions | **`D:SN`** *(if nullable)* or **`D:R`** |
| `Assessment 1 ──< Task.assessmentId` | `D:C` | **RISKY** — inconsistent with `StudySession` (`D:SN`) | **`D:SN`** *(preserve study tasks)* |
| `FocusLoop 1 ──< StudySession.focusLoopId` | **NO FK (`F9`)** | **23 live orphans right now!** | Clean orphans → **`D:SN`** |
| `AcademicTerm → TermClosure` / `TermBreak` | `D:C` | Legitimate pure dependents / closure | Keep **`D:C`** |
| `Tile / ModuleOffering → ModuleViewConfiguration` / `TileHistory` | `D:C` | Legitimate UI config / history | Keep **`D:C`** |
| `practice_questions ↔ topic_buckets` (`practice_question_topics`) | `D:C` | Legitimate M:N bridge | Keep **`D:C`** |
| `module_vault_links` / `study_section_progress` / `weekly_coverage_snapshots` → `ModuleOffering` | **NO FK (`F9`)** | Unenforced app-only refs | Add DDL FK **`D:C`** |
| `bi_weekly_snapshots` → `ModuleOffering` / `AcademicTerm` | **NO FK (`F9`)** | Unenforced app-only refs | Add DDL FK **`D:SN`** *(preserve historical snapshots)* |
| `focus_session_slots` → `ModuleOffering` / `Assessment` / `Task` | **NO FK (`F9`)** | Unenforced app-only refs | Add DDL FKs: `offering` **`D:C`**, `assessment`/`task` **`D:SN`** |
| `Assessment` / `Task` → `StudySession.(assessmentId, taskId)` | `D:SN` | Legitimate nullable optional refs (`0..1`) | Keep **`D:SN`** |

### 2.4 Safe, Offline-First SQL Blueprint (Migrations `048` & `049`)

> [!TIP]
> **HLC & Offline-First Safety:** Follow `MigrationRules.md` — wrap every rebuild with `PRAGMA foreign_keys = OFF;` → create `_new` table → copy & sanitize rows → drop old → rename → rebuild indexes → `PRAGMA foreign_key_check;` → `PRAGMA foreign_keys = ON;`. Always test against a **cloned copy** of the DB first!

```sql
-- =====================================================================
-- MIGRATION 048: Orphan Cleanup, Missing Constraints & Read Views
-- (Additive & non-destructive — safe for HLC sync & existing backups)
-- =====================================================================

-- 1. Clean 23 live orphaned StudySession.focusLoopId rows
UPDATE StudySession
   SET focusLoopId = NULL
 WHERE focusLoopId IS NOT NULL
   AND focusLoopId NOT IN (SELECT id FROM FocusLoop);

-- 2. Normalize any legacy 'Submitted' assessment statuses remaining
UPDATE Assessment
   SET status = 'Waiting for Grading'
 WHERE status = 'Submitted';

-- 3. Clean orphaned module references before enforcing FKs in 049
DELETE FROM module_vault_links
 WHERE moduleOfferingId NOT IN (SELECT id FROM ModuleOffering);
DELETE FROM study_section_progress
 WHERE moduleOfferingId NOT IN (SELECT id FROM ModuleOffering);
DELETE FROM focus_session_slots
 WHERE moduleOfferingId NOT IN (SELECT id FROM ModuleOffering);

-- 4. New 1NF tables (mirror JSON columns during transition release)
CREATE TABLE IF NOT EXISTS module_prerequisites (
    moduleId       TEXT NOT NULL,
    prereqModuleId TEXT NOT NULL,
    ruleType       TEXT NOT NULL DEFAULT 'hard'
                   CHECK(ruleType IN ('hard', 'coreq', 'recommended')),
    minMark        REAL NOT NULL DEFAULT 50.0,
    hlc            TEXT,
    PRIMARY KEY (moduleId, prereqModuleId),
    FOREIGN KEY (moduleId)       REFERENCES Module(id) ON DELETE CASCADE,
    FOREIGN KEY (prereqModuleId) REFERENCES Module(id) ON DELETE RESTRICT
);

CREATE TABLE IF NOT EXISTS focus_loop_phases (
    id              TEXT PRIMARY KEY,
    focusLoopId     TEXT NOT NULL,
    sortOrder       INTEGER NOT NULL,
    phaseType       TEXT NOT NULL CHECK(phaseType IN ('focus', 'break', 'review')),
    durationMinutes INTEGER NOT NULL CHECK(durationMinutes > 0),
    label           TEXT NOT NULL,
    hlc             TEXT,
    FOREIGN KEY (focusLoopId) REFERENCES FocusLoop(id) ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS vault_reading_speeds (
    moduleOfferingId TEXT NOT NULL,
    contentType      TEXT NOT NULL,
    minutesPerClu    REAL NOT NULL CHECK(minutesPerClu > 0),
    hlc              TEXT,
    PRIMARY KEY (moduleOfferingId, contentType),
    FOREIGN KEY (moduleOfferingId) REFERENCES ModuleOffering(id) ON DELETE CASCADE
);

-- 5. 3NF convenience VIEW eliminating Assessment.moduleCode reads
CREATE VIEW IF NOT EXISTS v_assessments_full AS
SELECT a.*,
       m.moduleCode AS canonicalModuleCode,
       m.moduleName,
       mo.anchorTermId
  FROM Assessment a
  JOIN ModuleOffering mo ON a.moduleOfferingId = mo.id
  JOIN Module m          ON mo.moduleId        = m.id;

-- 6. UP Internal Exception Report VIEW (Coursework weight != 100% / Missing Exam)
CREATE VIEW IF NOT EXISTS v_module_exceptions AS
SELECT mo.id AS moduleOfferingId,
       m.moduleCode,
       mo.status AS offeringStatus,
       ROUND(COALESCE(SUM(CASE WHEN a.deletedAt IS NULL AND a.isNonGraded = 0 AND a.isConditional = 0
                               THEN a.weight ELSE 0 END), 0), 2) AS courseworkWeightSum,
       COUNT(CASE WHEN a.deletedAt IS NULL AND a.status = 'Overdue' THEN 1 END) AS overdueCount,
       mo.calculated_current_semester_grade AS bankedPoints,
       m.minExamEntrance
  FROM ModuleOffering mo
  JOIN Module m ON mo.moduleId = m.id
  LEFT JOIN Assessment a ON a.moduleOfferingId = mo.id
 WHERE mo.deletedAt IS NULL
 GROUP BY mo.id;
```

```sql
-- =====================================================================
-- MIGRATION 049: Referential Integrity Hardening (Table Rebuilds)
-- Pattern: PRAGMA foreign_keys = OFF; CREATE *_new; INSERT; DROP; RENAME;
--          PRAGMA foreign_key_check; PRAGMA foreign_keys = ON;
-- =====================================================================

-- A. PendingAiMigrations: enforce NOT NULL + CHECK(status IN ('PENDING','ACCEPTED','REJECTED'))
--    (Fixes F6)
--    status TEXT NOT NULL DEFAULT 'PENDING' CHECK(status IN ('PENDING', 'ACCEPTED', 'REJECTED'))

-- B. AcademicInfo: add createdAt, updatedAt, deletedAt TEXT columns (Fixes F12)

-- C. StudySession: restore moduleOfferingId FK (D:R, fixes Mig 037 regression),
--    add focusLoopId FK (D:SN, fixes F9), and add status column:
--    status TEXT NOT NULL DEFAULT 'completed' CHECK(status IN ('completed','discarded','interrupted'))
--    (Fixes F8; maintain read alias / mapper during transition)

-- D. Add missing DDL FKs on:
--    - module_vault_links.moduleOfferingId       -> ModuleOffering(id) ON DELETE CASCADE
--    - study_section_progress.moduleOfferingId   -> ModuleOffering(id) ON DELETE CASCADE
--    - weekly_coverage_snapshots.moduleOfferingId-> ModuleOffering(id) ON DELETE CASCADE
--    - bi_weekly_snapshots.moduleOfferingId      -> ModuleOffering(id) ON DELETE SET NULL (nullable)
--    - bi_weekly_snapshots.termId                -> AcademicTerm(id)   ON DELETE SET NULL (nullable)
--    - focus_session_slots.moduleOfferingId      -> ModuleOffering(id) ON DELETE CASCADE
--    - focus_session_slots.assessmentId          -> Assessment(id)     ON DELETE SET NULL
--    - focus_session_slots.taskId                -> Task(id)           ON DELETE SET NULL

-- E. Harden master->history cascades from D:C to D:R (Fixes F10):
--    - Degree -> AcademicTerm.degreeId           (ON DELETE RESTRICT)
--    - AcademicTerm -> parentTermId              (ON DELETE RESTRICT)
--    - AcademicTerm -> ModuleOffering            (ON DELETE RESTRICT)
--    - Module -> ModuleOffering                  (ON DELETE RESTRICT)
--    - ModuleOffering -> Assessment / ModuleExam (ON DELETE RESTRICT)
--    - ModuleOffering -> practice_tests / topic_buckets (ON DELETE RESTRICT)
--    - practice_tests -> practice_attempts       (ON DELETE RESTRICT)
--    - Assessment -> Task.assessmentId           (ON DELETE SET NULL)
--    - topic_buckets -> practice_questions       (ON DELETE SET NULL)

-- F. Retire 5 dead ops_repl_* tables ONLY in P4 after confirming 0 backup imports need them:
--    DROP TABLE IF EXISTS ops_repl_beat_attempts;
--    DROP TABLE IF EXISTS ops_repl_replays;
--    DROP TABLE IF EXISTS ops_repl_replay_attempts;
--    DROP TABLE IF EXISTS ops_repl_bossfight_attempts;
--    DROP TABLE IF EXISTS ops_repl_high_scores;
```

---

## Part 3 — INF 271 Use Case Refinement & Student Pain-Point Solutions

### 3.1 Splitting Overloaded Use Cases (INF 271 Ch 1 Atomic Goal Rule)

| Current Overloaded UC | Problem | Refined Atomic Use Cases (`Active Verb + Singular Noun`) |
| :--- | :--- | :--- |
| **`UC 1.5`** *Synchronize Cloud Data & Handle 401/Sign-Out* | Bundles happy-path HLC sync, ETag 412 retry, 401 token refresh, and explicit user sign-out. | **`1.5`** *Synchronize Cloud Snapshot* (calls `1.4` `<<uses>>` on missing/expired token) · **`1.6`** *Revoke Session & Sign Out* |
| **`UC 3.1`** *Import ClickUP Table & Update Assessment* | Bundles clipboard parsing, semantic inference, inline editing, duplicate resolution, and bulk save. | **`3.1`** *Import ClickUP Gradebook Paste* (`Call → 2.4`, `<<extends>> ← 3.2`) · **`3.1b`** *Edit Assessment Mark & Weight* (shares identical `0–100%` weight-cap & `obtained <= max` validator!) |
| **`UC 5.3`** *Generate Academic Report* | Hides 4 distinct UP Business Report Types inside one generic oval. | **`5.3a`** *Export Detailed Gradebook* (Internal Detailed `.xlsx`/`.csv`) · **`5.3b`** *View Executive Standing Summary* (Internal Summary) · **`5.3c`** *Generate Credit Transcript* (External Output) · **`3.5`** *Audit Assessment & Entrance Exceptions* (Internal Exception) |

### 3.2 Four High-Value New Student Pain-Point Use Cases

1. **`UC 2.5` — Simulate Prerequisite & Graduation Progression** *(Subsystem 2, uses `module_prerequisites`)*
   - **UP Student Pain Point:** Failing one module (e.g., `STK 220` in Year 2 Sem 2) silently blocks `STK 310` and shifts graduation by a full year — Academic-OS currently only uses `prerequisites` to block deletion.
   - **Solution:** Forward topological dependency graph highlighting `Blocked` / `Eligible` / `Repeat Required` modules, computing projected earliest graduation term & ceremony window (UP Autumn/Spring), and surfacing prerequisite risks on `Academic Summary`.
2. **`UC 3.5` — Audit Exam-Entrance & Weight Exceptions** *(Subsystem 3, backed by `v_module_exceptions`)*
   - **UP Student Pain Point:** Students don't realize a module's coursework weights sum to `85%` or `110%`, an exam is missing, or a semester mark sits below `40%` until finals week — compounded by the `AcademicSummaryCalculator` false-`DQ'd` bug!
   - **Solution:** Proactive UP **Internal Exception Report** listing *only* offerings breaking rules: `courseworkWeightSum != 100%`, `missingModuleExam`, `overdueCount > 0`, `projectedEntrance < minExamEntrance` (correctly crediting `Waiting for Grading` weight!), and `unplannedWeight > 0`.
3. **`UC 4.5` — Analyze Study Effort vs. Grade Risk** *(Subsystem 4, uses `StudySession.wastedDurationMinutes` + `Assessment`)*
   - **UP Student Pain Point:** Logging focus time and wasted minutes feels disconnected when it doesn't warn you *before* a semester test that you're under-studying a high-weight module or suffering high distraction waste.
   - **Solution:** Feed `wastedDurationMinutes`, `planned vs actual`, and `daysUntilDue <= 14` (not `<= 3`!) into `PriorityEngine` and pre-test warning cards (`"High Waste / Low Prep on INF 271 ST2 — 2.5h logged vs 8h target, 38% wasted"`).
4. **`UC 5.5` — Generate Weak-Topic Focus Queue** *(Subsystem 5 → Subsystem 4 bridge)*
   - **UP Student Pain Point:** Practice Diagnostics (`practice_attempts`, `question_attempt_metrics`) and Obsidian Study Pacer (`study_section_progress`) already measure weak topics and friction, yet **zero** code connects them to the `Focus Launcher`.
   - **Solution:** One-click `"Study Weakest Topics"` queue ranked by `(1 - topicAccuracy) * examWeight * daysToExam`, pre-filling the `Focus Launcher` with the exact module, topic bucket, target minutes, and linked Obsidian section note.

### 3.3 UP 5-Type Business Report Coverage Map

| UP Report Type (`Ch 08 §5.1`) | Current Academic-OS Coverage | Recommended Improvement |
| :--- | :--- | :--- |
| **1. Internal Detailed** | Module `.xlsx`/`.csv` Export (`ExcelBridgeService`) | Exclude `isNonGraded`/`isConditional` from `SUM` formulas (`B6`); remove hardcoded `'academic-os'` sheet password. |
| **2. Internal Summary** | `AcademicSummaryPage` + BI Dashboard | Fix `termGpa = 0` placeholder (`B7`), fix `"0 mod s"` typos, add `*** END OF REPORT ***` footer on printable view. |
| **3. Internal Exception** | **MISSING (scattered badges only)** | Build dedicated **`UC 3.5` Exceptions Tab/Banner** (DQ risk, weight ≠ 100%, overdue, missing exam, high distraction waste). |
| **4. External Turnaround** | *(N/A — no paper stubs)* | Document digital equivalent: **AI Proposal Review (`AiReviewModal`)** — outbound diff preview returned via explicit `Approve` / `Reject`. |
| **5. External Output** | `CreditsReportTab` Printable Transcript / PDF | Fix `390×844` horizontal overflow, populate real `termGpa`, add clear UP-style `*** END OF TRANSCRIPT ***` + generation date. |

---

## Part 4 — Live `localhost:5173` E2E Test Matrix & INF 271 HCI Audit

### 4.1 Complete Use-Case Test Matrix (`http://localhost:5173`, `1440×900` & `390×844`)

| UC | Flow Tested | Status | Exact Findings, Bugs & Friction |
| :---: | :--- | :---: | :--- |
| **UC 1.1** | Onboarding, Profile & Reload | **PARTIAL** | All 9 profile fields save. **Critical `R1`:** `page.reload()` traps returning users on Slide 1 of Onboarding w/ no non-destructive Resume option. **High `R6`:** 3× `DatabaseError` on `Notification` table during load. Slide 1 `Next` occluded by Dev Time Controller; `u12345678@tuks.co...` truncates. |
| **UC 1.2** | Theme, Display, Clock & XP Settings | **PARTIAL** | Theme/Dynamic Styles/Clock/Effort toggles work. `Focus XP Earning Rate` radio didn't update on click; Settings dialog clipped right edge at `1440×900`. |
| **UC 1.3** | Backup Export / Restore / Reset | **PARTIAL** | JSON backup downloads cleanly (`academic-os-backup-2026-12-21.json`). No direct `.db` SQLite export button in Web UI. |
| **UC 1.4** | Google Drive Sign-In UI (Web) | **PARTIAL** | Sync tab correctly disables Drive on web, **but** `Profile & Degree` still renders an enabled `"Connect Google Drive"` button and fires repeated `"Cloud Sync Recommended"` toasts. |
| **UC 1.5** | Sign-Out / Switch Account UI | **PASS** | `"Erase & Switch Account"` & `"Delete All Data"` clearly labeled and accessible. |
| **UC 2.1** | Degree, Cross-Year Calendar & Terms | **PASS** | Single-year `2026` + Cross-Year preview work; `#/calendar` clean. Settings modal backdrop is semi-transparent (text bleed-through) and Semester header overlaps Quarters. |
| **UC 2.2** | Term Breaks & Date Validation | **FAIL** | **Critical `R2`:** Clearing Break Name crashes (`TermBreak: breakName is required`); saving a valid `April Recess` reports success yet silently drops the break. End-before-start & `DELETE`-typing guard work. |
| **UC 2.3** | Create Module Offerings | **PASS** | `INF 271` (50/50, 40% entrance) & `STK 220` created; empty & duplicate code validation work. |
| **UC 2.4** | Edit / Delete Module | **PASS** | Module edit persists; Delete modal opens & cancels cleanly *(note: missing non-assessment child counts per §3 Q4!)*. |
| **UC 3.1** | ClickUP Paste Importer | **PARTIAL** | `35/50` → `70%`, `8/10` → `80%` work. **Critical `R3`:** `\t\t` consecutive tabs collapse, shifting `30%`/`40%` weights into `Result (%)`, setting `Weight = 0%`, marking `Upcoming` → `Graded`! Inline edit silently ignores `35/50`. |
| **UC 3.2** | CSV Import, Scaled Buckets & Caps | **PARTIAL** | CSV column mapping & Scaled Buckets work. **Bug `R8`:** `Edit Assessment` allows saving `Weight = 90%` (`160%` total) with zero warning (unlike `New Assessment`). Controlled/uncontrolled React warnings on numeric inputs. |
| **UC 3.3** | Schedule / Edit `ModuleExam` | **PARTIAL** | Exam persisted (`IT 2-27`, Seat `14`). **Bug `R7`:** Duplicate React key `'exam-offering-INF 271-...'`, contradictory `LATE TODAY` + `Upcoming` badges, double-listed `Final Exam` in Category Details. |
| **UC 3.4** | Overdue Status Indicator | **PASS** | Red `LATE` / `Overdue` / days-ago badges & Priority `290` display on dashboard *(note `B3`: Action Center `PriorityEngine` returns `0` for `Overdue` in code path)*. |
| **UC 4.1** | Focus Launcher, Timer & Mini-Timer | **PARTIAL** | Module-bound stopwatch, pause, mini-timer (`19:49 PAUSED`), restore & save work. **Critical `R4`:** Custom Focus Flow drops active module → blocks save w/ no picker; `"Discard & Exit"` resets to `0s` without closing modal. |
| **UC 4.2** | Log Past Study Time | **PARTIAL** | Calculates Net Deep Focus (`40m`, `89%`). **Bug `R9`:** Wasted Time accepts `-5` & `60 > 45m`; modal stays open post-save with duplicate Save buttons. |
| **UC 4.3** | Assessment-Linked Tasks | **PARTIAL** | Linked task + `Complete & Grade` menu work. **Bug `R10`:** Shows `60m` default but saves `45m`; inherits overdue date silently; **no task Delete action found**; module picker stacks `New Module` drawer. |
| **UC 4.4** | Custom Focus Loops | **PARTIAL** | 2-phase loop saved, but `Save & Start` occluded by Dev Time Controller and drops active module (`R4`). |
| **UC 5.1** | Practice Diagnostics | **PASS** | Topic, 30m paper, live Q1/Q2 timer + laps, self-mark (`75.0%`), Radar/Quadrant/Evolution charts all work! Minor: `"Fill from 1 Topics"` grammar, `"null Details"` flash. |
| **UC 5.2** | Study Pacer / Obsidian Vault | **DESKTOP-ONLY** (`PARTIAL`) | Clean desktop-required fallback on web. **Bug `R12`:** `STK 220` Study Pacer shows global `40m/89%` instead of module-specific stats. |
| **UC 5.3** | Summary, GPA, Credits, Export & What-If | **PASS** | Weighted GPA (`70.33%`), What-If sliders, Printable Credits Transcript, `.xlsx`/`.csv` download all work. Minor: GPA modal ignores `Escape`, `"0 mod s"` typos, `STK 220` `"1 late"` + `"All caught up!"`, transcript overflows `390×844`. |
| **UC 5.4** | Custom Dashboard Tiles & Formula Builder | **FAIL** | Built-in templates work once user guesses to remove a tile under 5-tile cap. **High `R5`:** CSP blocks Monaco CDN → Formula Builder stuck on `"Loading..."`, `Save Tile` disabled, 2-col modal clipped. |
| **UC 6.1** | AI Advisor & Calendar Wizard (No Key) | **PASS** | Clean preview demo (`INF 272`, `INF 271`, `INF 225`), empty-key guard, offline What-If link *(lands on Overview instead of Analytics)*. |
| **UC 6.2** | Local MLX & MCP Stdio | **DESKTOP-ONLY** (`PARTIAL`) | Web shows Gemini BYOK settings; local MLX/OCR/MCP stdio are desktop-only by design. |
| **UC 6.3** | `AiReviewModal` | **PARTIAL** | Opens even when queue is empty, **but** lacks opaque card background (dashboard text bleeds through, buttons overlap badges), `"0 proposal s"` typo. |

*(Captured evidence visually verified at `browser_evidence/fd680e35-f429-483d-b336-0f2f4bfe4479/final_step_328.png`: confirms translucent toast overlapping `Overview | Analytics | Assignments` tab bar, clipped `Export Gradebook` bottom sheet occluded by Devtools + Dev Time Controller, and unchecked `"Schedule Final Exam"` checklist item.)*

### 4.2 INF 271 HCI Audit (Shneiderman's 8 Rules · 5 UI Principles · CRAP)

| Standard | Specific Violations Found in Live App | Concrete Fix |
| :--- | :--- | :--- |
| **Shneiderman #1: Consistency** | Raw score (`35/50`) works in modal but fails inline; weight-cap warns on `New` but not `Edit`; `Use What-If Simulator` routes to `Overview` not `Analytics`; `"0 mod s"` / `"0 proposal s"` / `"3 tile s"` / `"Fill from 1 Topics"` grammar bugs. | Centralize shared `parseRawScore()` & `validateWeightBucket()` helpers; add single `pluralize(n, singular)` util; route simulator deep-links to `?tab=analytics`. |
| **Shneiderman #2: Shortcuts** | `Escape` ignored by GPA Logic modal; `Add Tile` hidden until user removes a tile below 5. | Wire global `Escape` via shared `<Dialog>`/`<Sheet>`; show disabled `Add Tile (5/5 limit)` with tooltip. |
| **Shneiderman #3: Informative Feedback** | `"Calendar saved successfully!"` fires when `TermBreak` is silently dropped; `"null Details"` flash; `STK 220` shows `"1 late"` AND `"All caught up!"` simultaneously. | Return explicit save result counts from `CalendarService`; gate toast on actual persisted row diff; use single derived `hasOverdue` flag. |
| **Shneiderman #4: Closure** | `"Import Successful"` lacks `"Done"` CTA; `Log Study Session` stays open after save with duplicate Save buttons; `"Discard & Exit"` fails to close Focus sheet. | Auto-close or show primary `"Done"` button on every terminal action; unify single Save CTA. |
| **Shneiderman #5: Error Prevention** | `TermBreak` entity constructed on every keystroke (`R2`); `ClickUpPasteImporter` collapses `\t\t` (`R3`); `Wasted Time` allows `-5` and `> duration` (`R9`); `page.reload()` strands user at destructive `"Start Fresh"` (`R1`); `ConfirmDeleteModal` hides child session/exam/practice counts and allows `"Don't show again"`. | Validate on submit/blur (form DTO, not domain constructor); use `line.split('\t')` preserving empty cells; clamp/warn `0 <= wasted <= duration`; detect existing DB before rendering Onboarding; display full child-row impact counts on deletes. |
| **Shneiderman #6: Reversal** | No visible Delete button on Tasks (`R10`); `ConfirmDeleteModal` `"Don't show again"` disables safety net permanently. | Add soft-delete Task action + Undo toast (`5s`); keep cascade-impact confirmation for `>= 1` linked records. |
| **Shneiderman #7: Locus of Control** | Floating Dev Time Controller & TanStack Query Devtools occlude `Next`, `Save & Start`, `Export Excel`/`CSV`, bottom nav tab, and mini-timer Restore. | Gate dev widgets strictly to `?devtools=1` or collapsible corner toggle in `dev` mode (never covering fixed bottom CTAs); add bottom safe-padding. |
| **Shneiderman #8: Short-Term Memory** | `Edit Assessment` doesn't show current bucket remaining %; `Create Custom Focus Flow` loses active module context; `ModuleDetails` squeezes into ~462px narrow column even at `1440×900`. | Show live `Remaining: X%` badge in `Edit Assessment`; preserve `moduleOfferingId` in `FocusLoop` launch; fix desktop breakpoint width on `ModuleDetailsPage`. |
| **5 Principles & CRAP (Contrast / Repetition / Alignment / Proximity)** | **Contrast FAIL:** Translucent backgrounds on `AiReviewModal`, `Academic Calendar`, `Notifications`, and `CSV downloaded` toast cause severe text bleed-through (`final_step_328.png`). **Alignment/Proximity:** `Export Gradebook`, `New Academic Year`, `Complete Study Session`, and `Create Custom Tile` clip offscreen; `Credits Report` transcript overflows `390×844`. | Apply solid `bg-card` + elevated backdrop scrim (`bg-black/60`) on all modals/toasts/popovers; wrap toasts in `top-center` safe offset *above* tabs (or non-overlapping `bottom-center`); add `overflow-x-auto` wrapper on transcript table & max-h scrollable sheet bodies (`max-h-[85dvh] overflow-y-auto`). |

---

## Part 5 — Prioritized Implementation Roadmap (`P0`–`P4`) & Diagram Sync Checklist

### `P0` — Critical Correctness, Data-Loss & Live Crash Fixes *(Target: 1–2 days)*
| Task | Exact Files to Update | Verification |
| :--- | :--- | :--- |
| Fix `ClickUpPasteImporter` `\t\t` collapse, deterministic slug ID collision, `0–100%` weight & `obtained <= max` validation; share inline `parseRawScore()` | `ClickUpPasteImporter.tsx`, `clickUpParser.ts`, `AssessmentRow.tsx`, `EditAssessmentModal` | Unit tests for empty-score TSV rows + re-import over UUID rows |
| Fix `AcademicSummaryCalculator` false `DQ'd` (`Waiting for Grading` weight) + `PriorityEngine` `Overdue = 0` + `ModuleCalculator` `isConditional` / `semesterMarkOverride` | `AcademicSummaryCalculator.ts`, `PriorityEngine.ts`, `ModuleCalculator.ts` | Expand Vitest calculator suites (`ModuleCalculator.test.ts`, new `PriorityEngine.test.ts`) |
| Fix `mcp-server.ts` (`F3` column names, composite-PK `getSnapshot()`, `deletedAt = ''`) & `PendingAiMigrationService` (`F4` `diff.entityId`, TX lock, table whitelist, `tableToEntityMap`) | `src/mcp-server.ts`, `PendingAiMigrationService.ts` | `npm test` on `mcp_integration.test.ts` & `PendingAiMigrationService.test.ts` |
| Fix `CloudSyncService` (`F5` `'ops_streaks'` typo + add 9 missing tables to sync export/merge) | `CloudSyncService.ts`, `SyncSchemas.ts` | Extend `CloudSyncService.test.ts` round-trip test covering all 9 tables |
| Fix live crashes: `R1` reload-trap Onboarding, `R2` `TermBreak` empty-name crash & silent drop, `R4` Custom Focus Flow module loss & `Discard & Exit`, `R5` Monaco CSP block (local bundle or fallback), `R6` startup `Notification` errors | `AppShell.tsx` / `BootOrchestrator.ts`, `TermBreak.ts` / calendar editor, `FocusLoop` launcher & modal, `TileBuilderModal.tsx`, `NotificationService.ts` | Manual `localhost:5173` smoke test + Vitest |

### `P1` — Database Normalization & Referential Integrity Hardening *(Target: 2–3 days)*
1. Implement **Migration `048`** (clean 23 `focusLoopId` orphans, normalize `'Submitted'`, create `module_prerequisites`, `focus_loop_phases`, `vault_reading_speeds`, `v_assessments_full`, `v_module_exceptions`) + verify `047` runs cleanly on a **cloned** DB copy.
2. Implement **Migration `049`** (`PendingAiMigrations.status` CHECK [`F6`], `AcademicInfo` timestamps [`F12`], restore `StudySession.moduleOfferingId` FK + `focusLoopId` FK + `status` [`F8`/`F9`], add 8 remaining DDL FKs [`F9`], harden master→history cascades to `D:R` [`F10`], fix `ManageArchivedModulesPage.tsx:115` cross-offering filter [`B8`]).
3. Retire legacy `'Submitted'` from the 8 active callers (`F7`), fix `ExcelBridgeService.ts` non-graded `SUM`s (`B6`), and remove `Assessment.moduleCode` writes after switching readers to `v_assessments_full`.

### `P2` — Student Pain-Point Use Cases *(Target: 3–5 days)*
1. **`UC 2.5` Prerequisite & Graduation Progression Simulator** (uses `module_prerequisites` + handles missing `Degree` row `B9`).
2. **`UC 3.5` Unified Internal Exception Report** (powered by `v_module_exceptions`: weight ≠ 100%, DQ risk, missing exam, overdue, high waste).
3. **`UC 4.5` Study-Effort vs. Grade-Risk Early Warning** (wire `wastedDurationMinutes` + 14-day test horizon into `PriorityEngine` & `BusinessIntelligenceCalculator`).
4. **`UC 5.5` Weak-Topic Focus Queue** (wire `practice_attempts` / `study_section_progress` friction directly into `Focus Launcher`).
5. Compute real `termGpa` in `CreditsReportTab.tsx:212` (`B7`).

### `P3` — HCI Polish, Responsive Layout & Safety Confirmations *(Target: 2 days)*
- Fix opaque `bg-card` + backdrop scrims on `AiReviewModal`, `Academic Calendar`, `Notifications`, and non-overlapping toast placement.
- Move/hide Dev Time Controller & TanStack Devtools so zero primary CTAs are occluded.
- Fix `ModuleDetailsPage` `1440×900` narrow-column layout, scrollable bottom sheets (`max-h-[85dvh]`), and `CreditsReportTab` mobile `overflow-x-auto`.
- Full child-row cascade counts (`assessments`, `exams`, `tasks`, `sessions`, `practice_attempts`, `study_sections`) in `ConfirmDeleteModal` & `ConfirmTermDeleteModal` (+ Task Delete + Undo toast).
- Fix `R7` (`ModuleExam` duplicate key / badge), `R9` (`Wasted Time` validation + single Save), `R10` (`New Task` `60m` vs `45m`), `R11` (hide Google Drive button/toasts on unsupported web build), `R12` (`STK 220` scoped stats, `Escape` key, `pluralize()` helper).

### `P4` — Security Hardening & Legacy Cleanup *(Target: 1 day)*
- Migrate `electron/main.cts:1007-1084` `secure-tokens.json` from Base64 JSON to `electron.safeStorage` OS Keychain encryption (`F11`).
- Drop the 5 confirmed-dead `ops_repl_*` tables (after verifying backup restore compatibility) and scope `mcp-server.ts:getSnapshot()` away from dead `ops_*` & `schema_migrations` (`F2`).
- Expose direct `.db` SQLite backup export button on Web UI (`UC 1.3`).

### Verification Gate (Before Any Push)
Run in `/Users/taphysics/Long Term Projects/AcademicOS`:
- `npm run verify` (`tsc --noEmit`, `build:web`, `lint:changed`)
- `npm run test` (full Vitest suite, especially calculators, sync, MCP, migrations)
- Manual check on a **cloned** SQLite DB copy (`PRAGMA foreign_key_check;` returns 0 rows)

### 13-Diagram INF 271 Sync Checklist (Update After Each Phase)
| Phase Completed | Editable `.drawio` Diagrams to Update in `docs/diagrams/` |
| :--- | :--- |
| **`P0` (Fixes `F1`–`F5`, `B1`–`B4`, `R1`–`R6`)** | `06_Technical_Primitive_DFD_Level3` (remove Bug F4 note, add `UC 3.1` validation loop), `09_UML_Sequence_Diagrams_BCE` (remove Bug F4 note, show TX lock), `10_UML_Functional_Design_Class_Diagram` (shared `parseRawScore`/`validateWeightBucket`). |
| **`P1` (Migrations `048` & `049`, 1NF/3NF, `D:R`)** | `07_Technical_Physical_ERD_Core_Domain` & `08_Technical_Physical_ERD_Practice_And_Diagnostics` (change `D:C` → `D:R`, replace dashed `F9` refs with solid DDL FKs, add `module_prerequisites`/`focus_loop_phases`/`vault_reading_speeds`, drop `Mig 047 pending` tag, mark `PendingAiMigrations.status` CHECK, add `AcademicInfo` timestamps, remove `Assessment.moduleCode`!), `12_UML_State_Machine_Diagrams` (drop legacy `'Submitted'` note, map `StudySession.status`). |
| **`P2` (New UCs `2.5`, `3.5`, `4.5`, `5.5` + UC Splits)** | `01_Use_Case_Diagram_AcademicOS`, `02_Context_Diagram_Level0_DFD`, `03_Functional_Decomposition_Diagram`, `04_High_Level_DFD_Level1`, `05_Mid_Level_DFD_Level2_Gradebook_And_AI`, `11_UML_Activity_Diagrams_Swimlanes` (add `UC 2.5`/`3.5`/`4.5`/`5.5` & split `1.5`/`1.6`, `5.3a`–`c`). |
| **`P4` (`safeStorage` + dead `ops_*` cleanup)** | `13_UML_Deployment_And_System_Architecture` (update `F11` token note from Base64 JSON to `electron.safeStorage` OS Keychain). |


---

## Part 6 — Implementation & Verification Log

**Completed:** 2026-12-26  
**Gate 1 Verification:** **`[GATE 1 PASS]`** (read-only QA via `qa-verifier`, board `#56`)  
**Git Status:** Local working tree only (`## main...origin/main`, nothing pushed to GitHub; `102 files changed, 3786 insertions(+), 2264 deletions(-)` + new untracked modules/tests/diagrams)  
**Live User DB Safety:** `~/Library/Application Support/academic-os/academic_os_db.db` remained **completely untouched** (`3,129,344` bytes, `Dec 1 17:47` before & after); temporary `/tmp/academic_os_mig_test.db` deleted immediately after migration testing.

### 6.1 Verification Metrics (`#56`)
| Check | Command / Evidence | Result |
| :--- | :--- | :---: |
| **Typecheck + Web Build + Changed Lint** | `npm run verify` (`tsc --noEmit`, `build:web`, `lint:changed`) | **EXIT 0** (`tsc`: 0 errors; `vite build`: `12.23s`; working-tree ESLint on all new `.ts`/`.tsx` files: 0 errors, 0 warnings) |
| **Electron Main Typecheck** | `tsc --project tsconfig.node.json --noEmit` | **EXIT 0** *(rebuild `electron/main.cjs` before packaging desktop)* |
| **Full Vitest Suite** | `npm run test` | **61/61 test files, 479/479 tests PASSED** (`3.32s`) |
| **Cloned-DB Migration (`046→047→048→049`)** | `/tmp/academic_os_mig_test.db` (deleted post-check, `#51`) | **0 rows lost**, `PRAGMA foreign_key_check`: **0 violations**, `focusLoopId` orphans **`23 → 0`**, dead `ops_repl_*`: **`0`**, triggers preserved: **`12`** |
| **1NF & View Counts (Cloned DB)** | `048_inf271_normalization_and_views.ts` | `module_prerequisites: 0`, `focus_loop_phases: 10`, `vault_reading_speeds: 5`, `study_section_checklist_items: 333`; views: `v_assessments_full: 462`, `v_module_exceptions: 24` |
| **Monaco CDN Removal** | `grep -rn -i "monaco\|jsdelivr" src index.html` | **0 matches** (CSP kept strict) |

### 6.2 Shipped Items by Priority Tier (`P0`–`P4`)

#### `P0` — Critical Correctness, Data-Loss & Live Crash Fixes
- **R1 (Onboarding reload trap):** `AppShell.tsx`, `useLocalDataCheck.ts`, `OnboardingScreen.tsx` auto-resume existing data when `AcademicTerm`/`ModuleOffering` rows exist and add a non-destructive `"Resume Existing Data"` primary CTA.
- **R2 (`TermBreak` crash & silent drop):** Added plain `TermBreakDraft` DTO & helpers (`termBreakDraft.ts` + 6 tests); updated `YearDesigner.tsx`, `ManageCalendarPage.tsx`, `useTermBreakMutations.ts` (cache sync/invalidation root cause + verified read-back before toast), and `ConfirmTermDeleteModal.tsx` (opaque modal, `bg-black/60` scrim, full impact counts).
- **R3 / B4 (`ClickUpPasteImporter` `\t\t` collapse & validation):** `clickUpParser.ts` preserves empty TSV cells via `line.split('\t')`; `ClickUpPasteImporter.tsx` matches existing offering+name+type or assigns UUID; added shared `src/shared/utils/scoreValidation.ts` (`parseRawScore`, `validateWeightBucket`, `validateAssessmentImportRow`); `ImportCsvStep.tsx` shows primary `"Done"` CTA.
- **R4 / R9 (Focus custom flow & manual session validation):** Preserved `moduleOfferingId` through Custom Focus Flow → `Save & Start` (`QuickCreateFlow.tsx`, `FocusModeOverlay.tsx`, `FocusLoopCreator.tsx`); added inline `ModuleSelector` fallback & proper dialog close in `FocusCompletionSheet.tsx`/`FocusSessionContainer.tsx`; added `validateWastedMinutes()` (no silent clamping), immediate auto-close, and single Save button in `ManualSessionModal.tsx`.
- **R5 (Tile Formula Builder CSP failure):** Removed `MonacoFormulaEditor.tsx`; added local monospace `FormulaEditor.tsx` + `formulaEditorUtils.ts` (cursor-aware variable insertion, helper chips, live syntax preview/validation); fixed responsive modal clipping; showed disabled `"Add Tile (5/5 limit)"` CTA with tooltip (`ModuleStatsGridEditable.tsx`).
- **R6 (Startup `Notification` errors):** Added cached `hasNotificationTable()` guard in `NotificationService.ts` (+ updated `NotificationService.test.ts` in `#54`).
- **F3 / B1 (`mcp-server.ts`):** Fixed `assessmentName`/`assessmentType` columns, soft-delete predicate `(deletedAt IS NULL OR deletedAt = '')`, composite-PK `getSnapshot()` keys, and scoped snapshot away from `schema_migrations` / `ops_repl_%`.
- **F4 (`PendingAiMigrationService.ts`):** Fixed `diff.entityId ?? diff.id`, moved `findById`/`isPending` inside `UnitOfWork.execute()` with atomic `WHERE id = ? AND status = 'PENDING'`, enforced `ALLOWED_HLC_STAMP_TABLES` whitelist, logged HLC catch errors, and added 13 missing table-to-entity mappings.
- **F5 (`CloudSyncService.ts`, `SyncSchemas.ts`, `types.ts`):** Fixed `'ops_streak'` → `'ops_streaks'`, pruned 4 dead `ops_*` whitelist entries, and wired all 9 missing tables (`TermBreak`, `TermClosure`, `TileHistory`, `focus_session_slots`, `practice_sections`, `practice_question_topics`, `module_vault_links`, `bi_weekly_snapshots`, `weekly_coverage_snapshots`) with composite-PK merge support.
- **B2 / B3 / B5 (`AcademicSummaryCalculator`, `PriorityEngine`, `ModuleCalculator`):** Credited pending/unplanned weights so `Waiting for Grading` items stop triggering false `DQ'd`; included `'Overdue'` assessments in `PriorityEngine` with rescue multiplier + 14-day `StudyEffortContext`; filtered `!isExcludedFromWeight(a)` in `calculateRawSemesterMark()` / fallback path.

#### `P1` — Database Normalization & Referential Integrity Hardening
- **Migration `048_inf271_normalization_and_views.ts`:** Cleaned 23 live `StudySession.focusLoopId` orphans → `NULL`, normalized `'Submitted'` → `'Waiting for Grading'`, cleaned auxiliary orphans, created/backfilled 4 1NF transition tables (`module_prerequisites`, `focus_loop_phases`, `vault_reading_speeds`, `study_section_checklist_items` — keeping JSON columns mirrored for compatibility), and created `v_assessments_full` & `v_module_exceptions`.
- **Migration `049_inf271_referential_integrity.ts` & `MigrationRunner.ts`:** Added `requiresForeignKeysDisabled = true` (disables FKs *before* `BEGIN TRANSACTION`) and post-migration `assertCoreSchema()`; enforced `PendingAiMigrations.status` `NOT NULL CHECK(...)` (**F6**), added `AcademicInfo` timestamps (**F12**), restored `StudySession.moduleId` FK (`D:R`) + added `focusLoopId` FK (`D:SN`) + `status` CHECK (**F8/F9**), added missing DDL FKs on `module_vault_links`, `study_section_progress`, `weekly_coverage_snapshots` (`D:C`), `bi_weekly_snapshots` (`D:SN`), and `focus_session_slots` (`D:C`/`D:SN`), hardened master→history FKs to `ON DELETE RESTRICT` (`D:R`, **F10**), set `Task.assessmentId` to `D:SN`, and dropped 5 dead `ops_repl_*` tables (**F2**).
- **Repositories & Active `'Submitted'` Retirement (F7/B6/B8):** Dual-writes in `ModuleRepository` and `StudyPacerRepository`; `D:R` guard in `DegreeRepository.delete()`; child-count helpers for delete modals; graceful retired-table handling in `OpsReplRepository`; active `'Submitted'` branches retired to import normalization only (`normalizeAssessmentStatus()`); `ExcelBridgeService.ts` excludes non-graded/conditional rows & removes hardcoded `'academic-os'` password; `ManageArchivedModulesPage.tsx` filters by `moduleOfferingId`.

#### `P2` — Student Pain-Point Use Cases
- **`UC 2.5` Prerequisite & Graduation Simulator:** `ProgressionSimulator.ts` + `PrerequisiteProgressionPanel.tsx` (+ tests; handles missing `Degree` row **B9**).
- **`UC 3.5` Unified Internal Exception Report:** `ExceptionAuditCalculator.ts` + `AcademicExceptionsPanel.tsx` (+ tests).
- **`UC 4.5` Study-Effort vs. Grade-Risk Warning:** `BusinessIntelligenceCalculator.ts` + `PriorityEngine.ts` + `EffortVsGradeRiskCard.tsx` (14-day horizon + distraction waste ratio).
- **`UC 5.5` Weak-Topic Focus Queue:** `WeakTopicQueueCalculator.ts` + `WeakTopicFocusQueue.tsx` (+ tests; one-click launch into Focus Timer).
- **B7 (Real Term GPA Transcript):** `creditsTermGpa.ts` + `CreditsReportTab.tsx` (computed weighted term GPA, `overflow-x-auto` at `390×844`, `*** END OF TRANSCRIPT ***` + timestamp footer).

#### `P3` — HCI Polish, Responsive Layout & Safety Confirmations
- **R7 / R8 / R10 / R11 / R12:** Inline `35/50` parsing & dedup/badge consistency (`AssessmentRow`, `AssessmentCard`, `AssessmentList`, `AssignmentsPanel`, `AssessmentDetailsModal`, `AssessmentEditorPanel`, `CreateAssessmentDrawer`); Task `60m` default, overdue-date hint & soft-delete + 5s Undo toast (`TaskCreationModal`, `ModuleSelector`, `deleteTaskWithUndo.ts`); Settings XP rate radio normalization (`SystemSettingsStep.tsx`, `SettingsPage.tsx`), hidden web Drive CTA + suppressed `'Cloud Sync Recommended'` toast (`Dashboard.tsx`, `CloudSyncSettingsTab.tsx`); `ModuleDetailsPage.tsx` `max-w-7xl` desktop layout, reactive `ModuleExam` query, `?tab=` deep-link, module-scoped `StudyHubPage.tsx`, `pluralize.ts` across modals/cards/panes, `Escape` handler on GPA modal.
- **Surfaces, Sheets & Devtools:** Opaque backgrounds + `bg-black/60` scrims on `AiReviewModal`, `NotificationCenter`, `ConfirmDeleteModal` (child counts + disabled `"Don't show again"` when children exist), `ConfirmTermDeleteModal`, `ToastProvider`, and `UndoToast`; `Sheet.tsx` `max-h-[85dvh]` ceiling; Dev Time Controller & Query Devtools gated behind `?devtools=1` (`devtoolsFlag.ts`).

#### `P4` — Security Hardening & Legacy Cleanup
- **F11 (Desktop Token Encryption):** `electron/main.cts` migrates `secure-tokens.json` to `electron.safeStorage.encryptString()`/`decryptString()` (`enc:v1:`) with one-time migration from legacy Base64 JSON and `b64:v1:` fallback when OS encryption is unavailable.
- **F2 (Dead Tables):** Dropped 5 dead `ops_repl_*` tables in Migration `049` and scoped `mcp-server.ts:getSnapshot()` away from `ops_repl_%` & `schema_migrations`.
- **UC 1.3 (Web `.db` Export):** Added `exportSqliteBackup.ts` and `"Export SQLite (.db)"` buttons in `SettingsPage.tsx` and `CloudSyncSettingsTab.tsx`.

### 6.3 Honestly Deferred Follow-Ups (Not Claimed as Shipped)
- **`Assessment.moduleCode` column removal:** Base column remains on `Assessment` for compatibility alongside the new `v_assessments_full` canonical view (`canonicalModuleCode`).
- **`Task.moduleId` / `StudySession.moduleId` column rename:** Column names remain `moduleId` (referencing `ModuleOffering.id`, now with DDL `D:R` FK); `StudySession.status` is enforced in DDL (`049`) while `src/types.ts` `StudySession` declaration & `PomodoroSessionRepository.ts` write path remain follow-up work.
- **`Assessment.status` DDL `CHECK` tightening:** Still permits legacy `'Submitted'` for importing old backups; active runtime paths are retired and Mig `048` normalizes existing rows.
- **`src/application/invalidationPolicy.ts`:** Lacks a `'termBreaks'` entity (currently handled locally inside `useTermBreakMutations.ts`).
- **Desktop binary rebuild & `package.json` cleanup:** Run `npm run build:electron-main` to regenerate `electron/main.cjs` from `electron/main.cts` before desktop release; `@monaco-editor/react` remains in `package.json` (unused, zero imports in `src/`).
- **Deferred 1NF decompositions (items 5–6 in §2.1):** `Module.grade_composition`, `StudySession.tags`, `Tile.displayFormat`/`colorThresholds`, `SystemSettings.notifications`, `Notification.actionData` remain JSON/text for a future migration.
- **Pre-existing ESLint warnings & `max-w-8xl`:** Legacy `no-explicit-any`/`react-hooks/refs` warnings in pre-existing modified files and `max-w-8xl` in `PageContainer.tsx`/`MainLayout.tsx` were outside this sprint's scope.

### 6.4 Synced INF 271 Diagrams (`docs/diagrams/` + `rendered/*.png`)
All 12 affected diagrams were regenerated via Python (`gen_dfd_ucd.py`, `gen_erd_class.py`, `gen_uml_behavior.py`), validated as well-formed XML (`shadow="0"`, zero `D:NR` edge rules, empty `MANUAL (PSA: None)` left lanes, strict BCE, flat Lec 18 state machines), exported to 2× PNG via `/opt/homebrew/bin/drawio`, and visually inspected via `read_file`:
- **Updated & re-rendered (12):** `01_Use_Case_Diagram_AcademicOS` (29 UCs: added `1.6`, `2.5`, `3.5`, `4.5`, `5.5`; refined `3.1a/b`, `5.3a–c`), `03_Functional_Decomposition_Diagram`, `04_High_Level_DFD_Level1`, `05_Mid_Level_DFD_Level2_Gradebook_And_AI`, `06_Technical_Primitive_DFD_Level3` (F4/F6 resolved, `UC 3.1` validation loop), `07_Technical_Physical_ERD_Core_Domain` (Mig `047`/`048`/`049`, `D:R`, `F6`/`F8`/`F9`/`F10`/`F12` resolved), `08_Technical_Physical_ERD_Practice_And_Diagnostics` (Mig `048`/`049`, `D:R`/`D:SN`/`D:C`, dead `ops_repl_*` dropped), `09_UML_Sequence_Diagrams_BCE` (F4 resolved), `10_UML_Functional_Design_Class_Diagram` (`scoreValidation`, `ProgressionSimulator`, `ExceptionAuditCalculator`, `WeakTopicQueueCalculator`, `StudySession.status`, F4 resolved), `11_UML_Activity_Diagrams_Swimlanes`, `12_UML_State_Machine_Diagrams` (F6/F7/F8 updated), `13_UML_Deployment_And_System_Architecture` (F11 `electron.safeStorage`, F5 resolved, Mig `049`).
- **Unchanged (1):** `02_Context_Diagram_Level0_DFD` (already balanced cleanly with zero stale notes).
