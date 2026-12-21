# Academic OS - Frequently Asked Questions

Have a question? We've compiled a list of common questions and answers below.

## Table of Contents
- [General Questions](#general-questions)
- [Data and Privacy](#data-and-privacy)
- [Modules and Assessments](#modules-and-assessments)
- [Features and Customization](#features-and-customization)
- [Troubleshooting](#troubleshooting)

---

## General Questions

#### What is Academic OS?
Academic OS is your personal, offline-first analytical engine designed to be the single source of truth for your academic performance. It helps you track grades, manage your workload, and understand what you need to do to achieve your academic goals.

#### What platforms is Academic OS available on?
Academic OS is available for:
*   **Desktop:** Windows 10/11, macOS 11+, and Linux.
*   **Mobile:** Android (Native App) and iOS (Web/PWA).

#### Is Academic OS free?
Academic OS is proprietary software. The compiled binary releases are available for personal, non-commercial use as per the terms of the license.

#### Can I collaborate with friends or classmates using Academic OS?
No. Academic OS is designed as a **single-user, personal tool**. All data and features are for your individual use. There are no social or multi-user capabilities.

---

## Data and Privacy

#### Is my academic data safe? Where is it stored?
**Your data is 100% private.**
*   **Local First:** By default, all data is stored locally on your device in a secure SQLite database.
*   **Cloud Sync (Optional):** You can opt-in to **Cloud Sync** to backup your data to your personal Google Drive. This data remains private to you and is not accessible by us or anyone else.

#### Can Academic OS import my grades from ClickUP / my university LMS?
Yes — without giving us your university login. Academic OS never connects directly to third-party portals, keeping your credentials private. Instead, copy-paste your gradebook table into **Settings → Import/Export Assessments → Paste from ClickUP / LMS** (zero API key required), upload a CSV template, or optionally use the AI PDF Parser with your own Gemini API key.

#### Do I need a Gemini API key to use Academic OS?
No. Core features — Grade Tracking, What-If Simulation, ClickUP Paste Import, Cross-Year Calendars, Credits Report, and the Focus Timer / Study Pacer — work 100% locally with **no API key**. A free Bring-Your-Own-Key (BYOK) Gemini API key is only needed for AI Advisor chat, AI Calendar PDF/text extraction, and AI PDF assessment parsing. The key stays locally on your device and connects directly to Google over HTTPS.

#### Does Academic OS support cross-year academic calendars (e.g., 2026–2027)?
Yes. In **Settings → Academic Calendar → Add Year**, choose **Cross-Year (`2026–2027`, Sep–Aug)** or a **Single Year (`Jan–Dec`)**, then configure semesters, quarters, and recess/exam breaks.

#### How do I move my data to a new computer or phone?
You have two options:
1.  **Cloud Sync (Recommended):** Simply sign in with your Google Account on the new device. Your data will automatically sync.
2.  **Manual Backup:**
    *   **Old Device:** Go to `Settings > Data Management > Export Full Backup` to save a `.json` file.
    *   **New Device:** Go to `Settings > Data Management > Import from Backup` and select that file.

#### What happens if my computer crashes?
If you have **Cloud Sync** enabled, your data is safe in your Google Drive and can be restored instantly. If you use the app offline, we recommend performing regular manual backups (`Export Full Backup`) to an external drive.

---

## Modules and Assessments

#### How do I sign out of Google Drive (or switch accounts on a shared computer)?
Click **`Sign Out`** from the top-bar sync popover, **Settings → Cloud Backup & Sync**, **Settings → Profile & Degree → Account & Session**, or the mobile drawer footer. Signing out keeps your local data intact on the device; on a shared computer, choose **`Sign Out & Erase Device`** to run the backup-first reset wizard.

#### What's the best way to get my course data into the app?
1.  **Zero-Key Paste from ClickUP / LMS:** Copy-paste your gradebook table directly in **Settings → Import/Export Assessments** (supports `70.01%`, `0/50` fractions, `Non-graded`, and `Sick Test` rows).
2.  **CSV Import:** Download the template and bulk import from Excel/Sheets.
3.  **Manual Entry:** Use **`+` → Create Assessment** (supports raw `obtained / total` scores like `35 / 50`).

#### I dropped a course. Should I Archive it or Delete it?
**We strongly recommend you Archive it.**
*   **Archiving:** Hides the module from your dashboard but keeps the data for your records. (Restore via `Settings > Data Management`).
*   **Deleting:** Permanently erases the module and all its grades. This cannot be undone.

#### I made a mistake entering a grade. How do I fix it?
Open the assessment details (click on it in any list) and select **"Edit"**. Update the grade, and all your module stats—including term averages—will recalculate instantly.

---

## Features and Customization

#### What does the "Status Badge" mean?
It indicates your performance trend:
*   **On Track:** You are meeting your goals.
*   **Needs Attention:** You are falling slightly behind your target.
*   **At Risk:** Your current performance indicates you might fail or miss exam entry requirements.

#### What are "Tiles"?
Tiles are the widgets on your Module Details page. You can customize them:
*   **Layout:** Drag and drop to rearrange.
*   **Builder:** Create your own tiles using Excel-style formulas (e.g., `=AVERAGE(assessments.result)`) to track exactly what you care about.

---

## Troubleshooting

#### Windows is showing a blue "Windows protected your PC" screen.
This is the **Windows Defender SmartScreen**. It often flags new software. Click **"More info,"** and then click the **"Run anyway"** button to proceed.

#### I want to start over completely. How do I do that?
Go to **Settings → Full Backup & App Reset** (or **Profile & Degree → Sign Out & Erase Device**).
*   A two-step safety wizard asks you to download a backup first before confirming permanent erasure.
*   If Cloud Sync is enabled, you can also clear/reset your remote backup in **Settings → Cloud Backup & Sync** to prevent old data from re-syncing.
