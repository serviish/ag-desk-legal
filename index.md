# AG Desk — Legal & Privacy Hub

Welcome to the official legal documentation page for **AG Desk** (Android package `dev.aashishgahlawat.desk`), developed and published by **Ashish**.

---

## About AG Desk

**AG Desk** is an independent, local-first Android app for **personal, non-commercial** productivity—bringing together notes, spreadsheets, drawings, study tools (flashcards & question papers), PDF annotation, daily diary/reminders, local encrypted Vault storage, and personal expense tracking for users aged **18 and above**.

- **No accounts, ads, or developer servers:** Your data stays on your device (encrypted with SQLCipher AES-256 and AES-256-GCM in protected workspaces), or inside your own Google Drive only if you enable optional backup/sync.
- **Not a financial, tax, or government app:** AG Desk is not affiliated with any bank, UPI/payment provider, tax authority, government agency, or educational board.
- **Network & optional features:** When online, the app makes an anonymous check (at most once every 24 hours) to the signed static `app-config.json` below for app status, updates, and policy versions (GitHub Pages' CDN logs the connecting IP like any website). Optional Nearby Share uses encrypted local Wi-Fi (ECDH/HKDF/AES-256-GCM); optional ML Kit receipt OCR and Voice-to-Text (`SpeechRecognizer`) run only when triggered.

---

## Documents

- **[Privacy Policy (v4.2)](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html)** — How AG Desk stores data locally, the anonymous daily `app-config.json` status check, optional Google Drive (`drive.file`) backup/sync, on-device Google ML Kit receipt OCR diagnostics, local clipboard copy & auto-clear verification, Play Data Safety summary, DPDP Act 2023 & international (GDPR/CCPA) coverage, and data deletion / revocation instructions.
- **[Terms and Conditions (v4.2)](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html)** — Eligibility (18+ only), personal non-commercial license, remote read-only / status terms, non-financial / non-tax / non-government disclaimers, data-loss risks, feature evolution, acceptable use, export compliance, and liability limitations.
- **[Data Deletion Instructions](https://serviish.github.io/ag-desk-legal/DATA_DELETION.html)** — Step-by-step instructions to delete local data, remove optional Google Drive backups, revoke OAuth access, clear exported files, and request deletion of support emails, plus retention periods.
- **[Release Notes & Version History](https://serviish.github.io/ag-desk-legal/RELEASES.html)** — Version numbers, release dates, tracks, and Play Store release notes for AG Desk releases.

---

## At a Glance

| Field | Details |
| --- | --- |
| **Application Name** | AG Desk |
| **Android Package ID** | `dev.aashishgahlawat.desk` |
| **Developer / Data Fiduciary** | Ashish |
| **Policy & Terms Version** | 4.2 (Effective January 2, 2027) |
| **Audience** | Strictly **18+ only** |
| **Developer Backend / Ads** | No user accounts or ads in the current release (local-first; anonymous ≤1x/24h signed `app-config.json` check on GitHub Pages; optional Google Drive backup, encrypted Nearby Share, ML Kit OCR & Voice-to-Text) |
| **Signed Status File** | [`app-config.json`](https://serviish.github.io/ag-desk-legal/app-config.json) (ECDSA P-256 signed static config) |
| **Grievance / Support Email** | `serviishofficial@gmail.com` |
| **Grievance SLA** | Acknowledgement within **24 hours**; resolution within **15 days** |
| **Governing Law & Venue** | Laws of **India** — competent courts in **Sonipat, Haryana, India** |

---

## Play Data Safety Summary (Current Release)

| Question | AG Desk (Current Release) |
| --- | --- |
| **Data Collected by Developer** | **None** — no accounts, developer servers, analytics, or ad SDKs in the current release.* |
| **Data Shared with Third Parties** | **None by Developer** — optional Google Drive (`drive.file` scope via Google `AuthorizationClient`), Google ML Kit OCR (limited SDK diagnostics to Google), and Android `SpeechRecognizer` operate only when triggered.* |
| **Encrypted in Transit** | **Yes (HTTPS / ECDH+AES-256-GCM)** for `app-config.json`, Google Drive backups, and optional Nearby Share.* |

*\*Exceptions & third-party scope: (1) Fetching `app-config.json` sends no personal data, files, or device IDs, but GitHub Pages' CDN logs the connecting IP address like any website; (2) optional Nearby Share transfers selected files directly over your local Wi-Fi using encrypted ECDH/HKDF/AES-256-GCM (no internet servers); (3) optional Google Drive Backup & Sync, Google ML Kit receipt OCR, and Voice-to-Text (`SpeechRecognizer`) run only when enabled/triggered under their respective policies; (4) voluntary support or grievance emails sent to `serviishofficial@gmail.com` are handled solely to respond and resolve requests; and (5) independent handling/diagnostics by Android OS, Google Play (system crash/ANR reports per your device settings), OEM print services, external browsers, or Share Sheet apps are outside the App and governed by their own policies. See the full table in [Privacy Policy §5](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html).*

---

## Data Deletion & Google Account Revocation

AG Desk has **no developer-managed user accounts or cloud databases** (only an anonymous ≤1x/24h HTTPS GET to `app-config.json` on GitHub Pages when online; voluntary support emails to `serviishofficial@gmail.com` are used solely to respond and resolve requests):
- **Local data:** Delete items in the app (and empty Trash), clear app storage in Android Settings, or uninstall AG Desk.
- **Google Drive backups (if enabled):** Disconnect Google Drive inside AG Desk, delete the `AG Desk` folder in your Google Drive, and revoke AG Desk's OAuth access at any time via [Google Account Permissions](https://myaccount.google.com/permissions).

For full step-by-step instructions and retention details, see **[Data Deletion Instructions](https://serviish.github.io/ag-desk-legal/DATA_DELETION.html)**.

---

© 2026–2027 Ashish. All rights reserved.
