# Academic OS - User Guide

Welcome to Academic OS! This guide will walk you through everything you need to know to take control of your academic performance.

## Table of Contents
- [Getting Started: First-Time Setup](#getting-started-first-time-setup)
- [The Dashboard: Your Command Center](#the-dashboard-your-command-center)
- [Setting Up Your Academic Year](#setting-up-your-academic-year)
- [Managing Modules (Courses)](#managing-modules-courses)
- [Managing Assessments (Grades & Tasks)](#managing-assessments-grades--tasks)
- [Importing from ClickUP / LMS & Exporting](#importing-from-clickup--lms--exporting)
- [Focus Launcher, Study Pacer & Manual Logging](#focus-launcher-study-pacer--manual-logging)
- [Customizing Your Views](#customizing-your-views)
- [Profile, Credits Report, Cloud Sync & Sign Out](#settings--cloud-sync)

---

## Getting Started: First-Time Setup
Academic OS allows you to get started in seconds.

1.  **Experience Intelligence:** Swipe through the introductory slides to see what Academic OS can do.
2.  **Create Your Profile:**
    *   **Avatar:** Choose an icon that represents you.
    *   **Name:** Enter your name so the app can address you.
3.  **That's it!** You will be taken directly to your new Dashboard.

> **Note:** We believe in getting out of your way. Detailed configuration like your specific degree and subjects happens naturally as you use the app.

---

## The Dashboard: Your Command Center
The Dashboard gives you a high-level view of your current academic term.

*   **Workload Forecast:** A 7-day bar chart showing upcoming due dates.
*   **Priority Actions:** A smart list of your most urgent tasks.
*   **Modules Overview:** A grid of all your active modules.

---

## Setting Up Your Academic Year
When you first land on the Dashboard, it will look empty. This is normal!

1.  **Add an Academic Year:** Click the **"Add Academic Year"** button (or go to **Settings → Academic Calendar → Add Year**).
2.  **Select Cycle Type:** Choose a **Single Year** (e.g., `2026 · Jan–Dec`) or a **Cross-Year** cycle (e.g., `2026–2027 · Sep–Aug`).
3.  **Automatic Term Generation & Breaks:** The system generates standard semesters/quarters automatically. You can customize dates and add **Recess / Exam Periods / Public Holidays** (with live active-teaching-week calculations) inside **Settings → Academic Calendar**.

---

## Managing Modules (Courses)

#### Creating a New Module
Once your Year is set up, you can add your subjects.
1.  Click the **"+"** button (FAB on mobile, or "Add Module" on desktop).
2.  Select **"Create Module"**.
3.  **Module Details:** Enter the Course Code (e.g., COS 110), Name, Credits, and select the **Term** it belongs to.
4.  Click **"Save Changes"**.

#### Managing Your Module
Click on any Module Tile to open the **Module Details Page**.
*   **Vital Signs:** See your current average and progress instantly.
*   **Stats Grid:** View detailed breakdowns (Class Mark vs Exam Mark).
*   **Assessments:** Add and manage all tasks for this module here.

---

## Managing Assessments (Grades & Tasks)

#### Adding an Assessment
1.  From the Module Page, Assessments page, or `+` button, click **"Add Assessment"**.
2.  **Details:** Enter the Name, Parent Module, Type (`Quiz`, `Semester Test`, `Practical`, `Sick Test`, etc.), Weight (%), and Due Date.
3.  **Raw Fractional Marks or Decimal Percentages:** Enter either a decimal percentage (e.g., `70.01%`) or a raw score (`35 / 50`), which auto-computes `70.00%` while preserving your original score tooltip.
4.  **ClickUP-Friendly Flags:**
    *   **Ongoing / Non-graded:** Ideal for `Attendance` (`0%` weight, optional `TBC` due date, excluded from averages and urgent alerts).
    *   **Conditional / Sick Test:** Prevents unwritten optional tests from inflating coursework weights or distorting What-If projections.

#### Tracking Performance & Inline Editing
*   **Inline Quick-Edit:** On the global **Assessments** view (defaulted to **Any Date**), update **Status** (`Upcoming`, `Overdue`, `Graded`, `Missed`, etc.) or **Result (%)** straight from the table row.
*   **Clear Grade Labels:** Module headers distinguish **Coursework Average (`CW Avg`)** from **Banked Points (of 100%)**, and the **What-If Exam Simulator** models pass/distinction targets non-destructively.

---

## Importing from ClickUP / LMS & Exporting

#### Zero-Key Paste from ClickUP / LMS
1.  Open **Settings → Import/Export Assessments → ClickUP Paste & AI Parser**.
2.  Select the **`Paste from ClickUP / LMS`** tab (no API key required!).
3.  Copy-paste your gradebook table directly from ClickUP / Blackboard Ultra (handles decimal `%`, `0/50` fractions, `Ongoing / Not graded`, and sick tests automatically).
4.  Review/edit weights and dates in the live preview table and import in bulk.

#### Unified Excel (`.xlsx`) & CSV Export
*   From any **Module**, **Assessments**, or **Settings → Import/Export Assessments**, open the export modal, choose **Excel (`.xlsx` with live formulas)** or **CSV (`.csv`)**, toggle the columns you want (`Status`, `Type`, `Weight`, `Grade`, etc.), and download.

---

## Focus Launcher, Study Pacer & Manual Logging

*   **Start Focus Session (Light & Dark Mode Native):** Open via **Study Pacer → Quick Focus** or the `+` button. Pick your **Module** and **Working on** target using fast searchable sheets, choose a compact **Study Type** chip, enter an optional **Session Goal**, select **Stopwatch** or a **Focus Protocol** (`25m Sprint`, `90m Deep Study`, `120m Exam Sim`, **Smart Pomodoro**, or Saved Loops), and tap the sticky bottom launch button.
*   **Floating Mini-Timer:** Minimize an active session on mobile or desktop to keep a compact pill (`Pause` / `Restore`) hovering cleanly above navigation.
*   **Log Past Time (Unified):** Click **`Log past time`** from the launcher or **`+ Log Study Time`** on **Study Pacer** to open the prefilled **Log Study Session** sheet (supports linked assessments/tasks, distraction clamping, and local date preservation).

---

## Customizing Your Views

#### The Tile Builder
Personalize your Module pages with custom metrics.
1.  On a Module Page, open the menu (three dots) and select **"Customize View"**.
2.  Click **"Create New Tile"**.
3.  **Formula Engine:** Use Excel-style formulas to build unique stats.
    *   *Example:* `=AVERAGE(assessments.result)`
4.  **Visuals:** Choose from Progress Bars, Trend Lines, or simple Number stats.

---

## Settings & Cloud Sync

#### Profile, Degree & Credits Report
*   Open **Settings → Profile & Degree** to edit your Name, Surname, Student Number (`EMPLID`), Degree/Program, University, Campus, Specialization, Email/Phone, and Avatar/Initials — these automatically populate your printable **Credits Report**.

#### Cloud Sync & Sign Out
1.  Go to **Settings → Cloud Backup & Sync** and sign in with Google to synchronize across devices via your own Google Drive.
2.  **Sign Out anytime** from:
    *   The **top-bar sync icon** popover (`Sign Out`),
    *   **Settings → Cloud Backup & Sync** (`Sign Out` / `Sign Out & Dismiss` if expired),
    *   **Settings → Profile & Degree → Account & Session** (`Sign Out of Google` keeps local data; `Sign Out & Erase Device` resets for shared computers), or
    *   The **mobile drawer** footer beside `Settings`.

#### Importing / Restoring JSON Backups
*   Go to **Settings → Full Backup & App Reset** to export or restore a full `.json` backup.
