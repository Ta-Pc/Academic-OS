# Privacy Policy for Academic OS

**Last updated:** December 21, 2026

Academic OS ("we," "our," or "us") is a proprietary, local-first academic performance tracking tool developed by Sipho Zuma. This Privacy Policy explains how our application collects, uses, and protects your information when you use our web, mobile, and desktop applications (collectively, the "Service").

## 1. Information We Collect

### A. Google User Data
Academic OS uses Google OAuth 2.0 to authenticate you and access your Google Drive. We request access to the following scope:
* `https://www.googleapis.com/auth/drive.file` (or `drive.appdata`): This allows the application to save and retrieve your specific Academic OS database files (`.db` or `.json`) to synchronize your data across devices.

**We do not view, scrape, or store your personal Google Drive files unrelated to Academic OS.**

### B. Local Data & Session Storage
Your academic data (grades, modules, tasks) is stored locally on your device using SQLite (WASM on web/desktop, native SQLite on Android/iOS) and synchronized strictly to your own personal Google Drive. On web browsers, your short-lived Google OAuth access token is kept only in memory and tab-scoped `sessionStorage` so active sessions survive reloads and Restore Data flows — it is **never** written to `localStorage`, SQLite, or cloud backups. Signing out clears the local session and attempts best-effort Google token revocation.

### C. Optional AI Features (Bring Your Own Key)
AI features (AI Advisor, AI Calendar Setup, AI PDF Assessment Parser) are strictly optional. If you choose to configure a personal Google Gemini API key, it is stored locally on your device and sent directly to Google's Gemini API over HTTPS — never to developer-operated servers. Core features (including Grade Tracking, What-If Simulation, ClickUP Paste Import, and Focus Timer) work 100% locally with no API key.

## 2. How We Use Your Information
We use the information we collect solely to:
* Provide the cloud synchronization feature (backing up your academic data to your Google Drive).
* Resolve data conflicts between your devices (e.g., syncing changes from Android to Web).
* Generate performance analytics (graphs, transcript reports) within the app.

**We do not share, sell, or rent your personal data to third parties.** The developer (Sipho Zuma) has no access to your grades or personal files; they exist only on your device and your cloud storage.

## 3. Data Retention and Deletion
* **Retention:** Your data is retained as long as you keep the files in your Google Drive or local storage.
* **Deletion:** You can delete your data at any time by deleting the Academic OS files from your Google Drive or clearing your browser/app data.

## 4. Limited Use Policy
Academic OS's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## 5. Contact Us
If you have any questions about this Privacy Policy, please contact:

**Sipho Zuma**
Email: sip.zuma@gmail.com
GitHub: https://github.com/Ta-Pc
