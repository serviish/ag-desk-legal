# Privacy Policy — AG Desk

**Application Name:** AG Desk  
**Android Package ID:** `dev.aashishgahlawat.desk`  
**Developer / Data Fiduciary:** Ashish  
**Policy Version:** 4.2  
**Effective Date:** January 2, 2027  
**Last Updated:** January 2, 2027  
**Copyright:** © 2026–2027 Ashish. All rights reserved.

> **Companion Links:** [Legal Hub](https://serviish.github.io/ag-desk-legal/) · [Terms and Conditions](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html) · [Data Deletion](https://serviish.github.io/ag-desk-legal/DATA_DELETION.html)

> **Early-Access / Beta Notice:** This release of **AG Desk** is an early-access **beta** provided on a best-effort, **"as-is"** basis for testing and feedback. While we strive for reliability, it may contain bugs, crashes, or unexpected behavior. Please keep independent backups/exports of important data during beta testing.

---

> **Summary:** AG Desk is an independent, local-first **personal, non-commercial** productivity, notes, study, PDF annotation, and personal expense tracking application for users aged **18 and above**. It is **not** a financial, banking, payment, UPI, tax, or government app, and is **not affiliated with, endorsed by, or connected to** any government agency, tax authority, bank, payment/UPI provider, financial institution, or educational board. We operate **no user account system**, display **no advertisements**, collect **no personal data on developer servers**, and include **no developer analytics, tracking, or crash-reporting SDKs** in the current release. Your data stays locally on your device or, strictly if enabled by you, in your own Google Drive account (using the `drive.file` OAuth2 scope via Google's `AuthorizationClient`). When online, AG Desk makes a lightweight anonymous HTTPS GET request (at most once per 24 hours) to a signed static `app-config.json` file hosted on GitHub Pages for app status (including read-only mode), feature availability, update metadata, and policy/terms versions (no personal data, documents, or device IDs are sent; GitHub Pages' CDN logs the connecting IP address like any website). Optional on-device receipt OCR uses Google ML Kit, which may send limited SDK diagnostic metrics to Google under Google’s terms, and optional Voice-to-Text routes audio to Android’s system `SpeechRecognizer`.

---

## 1. Scope & Audience (18+ Only)
This Privacy Policy explains how **AG Desk** (developed and published by **Ashish**, referred to as **"Developer"**, **"Publisher"**, **"we"**, **"us"**, or **"our"**) handles information when you install or use the AG Desk Android application.

AG Desk is intended strictly for **individuals aged 18 and above** for **personal, non-commercial use**. It is an independent utility app with no affiliation to any government agency, tax authority, bank, UPI/payment provider, financial institution, or educational board. By confirming your age and accepting this Privacy Policy and our [Terms and Conditions](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html) on launch, you confirm that you are **at least 18 years old** and agree to the practices described here.

---

## 2. Information We Do Not Collect
AG Desk is built on a local-first model with no user accounts or tracking:
- We do **not** run developer-controlled cloud databases, dynamic API backends, or user account systems.
- We do **not** collect, view, transmit, sell, rent, or monetize your notes, financial entries, credentials, contacts, files, PINs, Recovery Codes, location, or usage analytics.
- We do **not** embed third-party ad networks, analytics SDKs, or developer crash-telemetry trackers in the current release. (See Section 4 for the anonymous daily `app-config.json` check, optional Google Drive authorization, Google ML Kit SDK diagnostics, and platform/OS diagnostics.)

---

## 3. How Your Data Is Stored on Your Device (Split-Storage Architecture)
Automatic Android cloud backups and Android 12+ device-to-device cable/wireless transfers are disabled (`android:allowBackup="false"`, `backup_rules.xml`, and `data_extraction_rules.xml`). AG Desk stores data locally inside your Android app sandbox:

1. **General Workspace (`public.db` — Unencrypted Local Storage):**  
   Regular Notes, To-Do lists, Temporary To-Dos/Drawings, Spreadsheets, Flowcharts, Drawings, Flashcard Decks, Question Papers, Events Hub items, Grid Studio image grids (including imported tile thumbnails), Templates, and Daily Diary entries are stored locally in an **unencrypted** Room/SQLite database so global search, home-screen widgets, and document loading stay fast. Optional **Sheet Review drafts** (`sheet_review_drafts_v1` preferences, one draft per workbook) and copied review attachment images (`filesDir/review_images/`) for non-protected spreadsheets are also stored locally **unencrypted** and are **excluded** from `.vault` backup archives until you finish/discard the review, clear app storage, or uninstall AG Desk (draft saving and local image copying are disabled for Protected sheets). Do not store confidential secrets or sensitive personal records in unencrypted workspace sections.
2. **Protected Workspaces (`vault.db` & `MDFENC1` — Encrypted Local Storage):**  
   - **Protected Notes & Vault Entries (Logins & Notes / legacy Secrets):** Stored inside an Android Keystore-backed encrypted **SQLCipher (AES-256)** database (SQLCipher 4.7.2) with additional **AES-256-GCM (`ENC:v2:`)** field-level encryption. (For backward compatibility when reading older migrated records, AG Desk retains support for decrypting legacy `ENC:v1:` PBKDF2-HMAC-SHA256 payloads using 50,000 iterations.) Moving a Note, Sheet, Drawing, or Flowchart to Protected Notes encrypts its content (including **inline images embedded in Notes** as base64 inside `document.content`). However, **external references and companion files are not re-encrypted**: phone photos/files linked in **Sheets** stay unencrypted in their original phone location, imported/background image files referenced by **Drawings** (`filesDir/drawing_images/`, `filesDir/drawing_bg_images/`) remain unencrypted on disk, and linked in-app documents (`mvdoc:...`) stay in unencrypted `public.db` unless separately moved to Protected Notes. (To store arbitrary files encrypted on disk, place them in **Vault Files**.)
   - **On-Device Strength Estimates (Informational Only):** Optional password-strength indicators and report counts for **Login** entries are calculated strictly on your device in memory only while the Vault is unlocked using basic length and character-mix heuristics. Entries are never transmitted to the Developer for review, and these estimates are not a security audit, approval, certification, or breach check.
   - **Expenses, Attachments, Shared Balances/People Directory, Recurring Expenses, One-Time Expenses & Activity Log:** Stored strictly inside the encrypted SQLCipher `vault.db` database and gated behind your PIN/Biometrics. Business/company, employee ID, and **GSTIN / Tax-ID** fields are not offered in the UI; records are strictly personal notes (including optional personal period end dates for household items such as monthly milk or newspaper), not statutory tax filings or commercial invoices. Any selected currency symbol is stored locally for display formatting only (no exchange rates or conversion).
   - **Personal Calculator (`More → Monthly Calc`, In-Memory Only):** Entries entered in the Personal Range Calculator are held strictly in device memory and are **not** written to disk or backups unless you explicitly convert them to a **Sheet** (unencrypted `public.db`) or move them to **Expenses** (encrypted `vault.db`, unlocked first).
   - **Vault Files (`raw_files/`) & Expense/Attachment/One-Time Expense Receipts (`receipts/`):** Encrypted on disk using streaming chunked **AES-256-GCM (`MDFENC1`)** derived from your device Master Key.
   - **PDF Studio (`pdf_studio/` — App Copies):** Imported PDFs, annotations, and metadata are stored locally as separate copies inside app storage (`filesDir/pdf_studio/`); your original phone PDF is never modified. PDFs moved to the Protected tab are gated behind your PIN/Biometrics inside the app UI, but are **not re-encrypted with `MDFENC1`/SQLCipher** — they keep only their own PDF password protection (if present) or remain unencrypted if unprotected or if you choose to remove the password from the app’s copy.
   - **UI Visibility Toggles (`Show Protected Notes` / `Show Vault`):** Both default to visible in **Settings → Security & Privacy**. Turning either off only hides UI entry points (cards, tabs, search results, and share pickers); data remains stored encrypted on-device behind your Master PIN/Biometrics. These toggles do not delete data and serve no legal or concealment purpose.
   - **Temporary View & Export Cache:** When opening an encrypted file in an external viewer or building encrypted local section archives, temporary decrypted/staging copies are written solely to private app cache (`cacheDir/secure_view_tmp/`). They are deleted after export completes and automatically on session lock and app startup; if the app crashes or is force-killed mid-operation, a temporary copy may remain inside private app cache until the next launch or until app cache is cleared.
3. **Authentication & Key Management:**  
   - Your Master PIN (6 digits) is verified locally using `PBKDF2WithHmacSHA256` with a 16-byte random salt and high iteration count (150,000 iterations in the current release).
   - Device Master Keys are wrapped using **Android Keystore** cryptographic keys and your PIN/Recovery Code.
   - Biometric unlock uses the Android OS `BiometricPrompt` framework (`androidx.biometric`); AG Desk never accesses or stores raw fingerprint or facial biometric data.
4. **Screen Protection:** Sensitive surfaces (lock/PIN screens, consent screen, and protected workspaces) apply `FLAG_SECURE` to help block screenshots and recents previews.
5. **Security Safeguards & Device Risk:** AG Desk relies on Android app-private sandboxing, Android Keystore, SQLCipher, and AES-256-GCM to protect stored records. However, no software or device storage is completely immune to malware, OS vulnerabilities, rooted or compromised devices, or physical theft, and the Developer is not liable for unauthorized access resulting from a compromised device (see [Terms and Conditions](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html), Section 9).
6. **Remote Status Cache Excluded from Backups:** Cached `app-config.json` status, revision, and check-timestamp preferences (`agdesk_remote_config`) are stored separately and **excluded** from `.vault` backup archives so restoring an older backup cannot roll back policy or app-status checks.

---

## 4. Optional Integrations, Permissions & Third-Party Diagnostics
Certain optional features interact with Android OS services, local Wi-Fi peers, or Google APIs only when initiated by you:

1. **Google Drive Backup & Sync (Optional):**  
   - **Scopes Used:** Only the `drive.file` OAuth2 scope via Google Play services `AuthorizationClient` (no separate `email` or `DEFAULT_SIGN_IN` identity scope is requested). After authorization, the app optionally reads the connected Google Drive account's email address from Drive's `about.get` (`user.emailAddress`) API and stores it locally solely to display and manage your backup session — we do not receive or store it on any developer server. The `drive.file` scope grants AG Desk access **strictly** to files and folders created by AG Desk inside your personal Google Drive (`AG Desk/`). We cannot read unrelated files in your Google Drive.
   - **Full Encrypted `.vault` & `.vaultdocs` Archives:** Protected client-side using your 6-digit Backup PIN via `PBKDF2WithHmacSHA256` with a 16-byte salt and high iteration count (120,000 iterations in the current release) + `AES-256-GCM` before upload or save. Full `.vault` archives include databases, Vault files, receipts, PDF Studio files, drawing images, Diary, and settings (up to the configured archive size limit — 300 MB in the current release) and can be restored in-app; `.vaultdocs` archives store Vault files only. Optional local per-section `.vault` exports (`Protected Notes`, `Expenses`, and `Vault`) and unencrypted `App Data` `.zip` exports are export-only archives for manual reference and cannot be restored via **Restore .vault**. Cached `app-config.json` status/revision state (`agdesk_remote_config`) is excluded so restoring an older backup cannot roll back policy or status checks. Backups, Drive sync, and exports are best-effort and may occasionally miss files or encounter encryption/import/export errors — always verify your backup and save important individual files separately outside AG Desk before updating, resetting, or uninstalling (see [Terms and Conditions](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html), Section 5).
   - **Individual Document Drive Sync:** Protected Notes and Vault Entries remain encrypted (`ENC:v2:`) or fail closed before upload; temporary items, one-time reminders, and raw Vault files are excluded from per-document Drive sync. Automatic Drive backup/sync uploads pause automatically while the App is in read-only mode, awaiting required policy/terms re-acceptance, or when `drive_backup` is disabled via `app-config.json` (manual local `.vault` export remains available).
   - **Third-Party Terms:** Data stored in your Google Drive is governed by [Google's Privacy Policy](https://policies.google.com/privacy) and [Google Terms of Service](https://policies.google.com/terms).
2. **Receipt OCR Scanner (Optional):**  
   Uses **Google ML Kit Text Recognition** (delivered via Google Play Services, which may download or update the on-device OCR model on demand) locally on your device to extract merchant, date, and total amount fields from receipt images. Receipt images and extracted text are **not** sent to developer servers or Google servers for OCR processing. However, per Google ML Kit documentation, the ML Kit SDK itself may transmit limited diagnostic and utilization metrics (such as API latency, error codes, device model, and per-installation diagnostic IDs) directly to Google under [Google ML Kit Terms of Service](https://developers.google.com/ml-kit/terms) and [Google's Privacy Policy](https://policies.google.com/privacy).
3. **Voice-to-Text / Voice Entry (`RECORD_AUDIO`, Optional):**  
   Triggered only when you tap a microphone button. Audio is routed to Android's system `SpeechRecognizer` service, which may process speech audio locally or via your device's configured speech recognition provider (such as Google Speech Services) under that provider's privacy terms. AG Desk does not record or store raw voice audio files.
4. **Nearby Share Over Local Wi-Fi (Optional, Encrypted Transport):**  
   Uses `NEARBY_WIFI_DEVICES` (`neverForLocation` flag on Android 13+, or `ACCESS_FINE_LOCATION` and `ACCESS_COARSE_LOCATION` on Android 12 and below strictly as mandated by Android OS for peer Wi-Fi/NSD discovery), `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`, and `FOREGROUND_SERVICE_DATA_SYNC` while transfers are active. Selected files travel directly peer-to-peer over your local Wi-Fi network without internet servers and are protected in transit with **ephemeral ECDH (P-256) key exchange + HKDF-SHA256 + AES-256-GCM** frame encryption. Before transfer starts, the sender displays a random **6-digit pairing PIN** (5-attempt cap) verified over the encrypted channel, and both devices display a batch summary (file count, total size, and type breakdown) without exposing filenames prior to approval. Receivers may optionally toggle **Auto-accept all** (off by default) and **Auto-rename conflicting files** (on by default). Ongoing and summary notifications display generic file counts only. You can pause or stop an active transfer mid-way on a **best-effort** basis (closing the socket and deleting staged data), though we cannot guarantee recall or stopping of bytes already transmitted to or received by the peer device.
5. **Media, Document & Contact Selection (Photo Picker, SAF & Contacts Picker):**  
   Uses the Android System Photo Picker, Storage Access Framework (`OpenDocument` / `OpenMultipleDocuments`), and system Contacts Picker (`Intent.ACTION_PICK` when adding a person in Shared Balances / People). AG Desk does **not** request broad storage/gallery or contacts permissions (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_EXTERNAL_STORAGE`, `READ_CONTACTS`) and only accesses specific files or contacts you select.
6. **Notifications & Reminders (`POST_NOTIFICATIONS`, `VIBRATE`, Optional):**  
   Used to display local scheduled reminders, payment/budget alerts, saved-file notifications, and foreground Nearby transfer status.
7. **Anonymous Remote Status Check (`app-config.json`, GitHub Pages):**  
   Uses `INTERNET` and `ACCESS_NETWORK_STATE` permissions when your device is online and the app is opened in the foreground to make a lightweight anonymous HTTPS `GET` request (at most once every 24 hours, or when you tap **Check again** / **About Me → Check App Status & Updates**) to a static, cryptographically signed `app-config.json` file hosted on GitHub Pages (`https://serviish.github.io/ag-desk-legal/app-config.json`). This check is used solely for compliance/maintenance read-only mode, feature kill switches, update availability metadata, and Policy/Terms version numbers. No personal data, documents, notes, expenses, accounts, or device identifiers are sent. As with any website fetch, GitHub Pages' CDN receives standard HTTP request metadata (including your connecting IP address) governed by [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). The App verifies the ECDSA P-256 signature and fails open if offline or unreachable. The `AD_ID` (Advertising ID) permission is **not** requested in the current release.
8. **Platform, OS & External App Diagnostics:**  
   Even though AG Desk sends no telemetry to developer servers in the current release, your device's operating system (Android), **Google Play** (system crash/ANR diagnostics based on your device's usage & diagnostics settings), OEM print services, external viewers/browsers you launch, and apps chosen in Android's Share Sheet operate independently under their own privacy policies and terms.
9. **System Clipboard (Local Copy & Auto-Clear Verification):**  
   - **Writes (`setPrimaryClip`):** AG Desk writes to your Android clipboard only when you tap a **Copy** action (such as notes, reports, emails, backup SHA-256 hashes, JSON/vCard fields, Vault Entries, or your Recovery Code). Copies of sensitive values (**Vault Entries**, **Recovery Code**, and **Spreadsheet Secret cells**) mark the clip sensitive (`ClipDescription.EXTRA_IS_SENSITIVE`) on Android 13+ to hide it from system previews and schedule automatic clearing after your chosen timeout (default **30 seconds**; configurable **Off / 30 sec / 60 sec / 2 min** in **Settings → Security & Privacy**).
   - **Reads (`primaryClip`):** AG Desk does **not** monitor the clipboard in the background or inspect unrelated copied text. The app reads the current clipboard **solely** when a scheduled secret auto-clear timer fires, strictly in memory on your device, to verify the clipboard still contains the exact text AG Desk placed there before clearing it (so newer text you copied is not erased). On Android 12+, the OS may briefly show a `"AG Desk pasted from your clipboard"` toast when this check runs. Standard text fields also support normal user-initiated Android paste.
   - **No Collection or Transmission:** Clipboard contents are never logged, stored, or transmitted to developer servers or third-party SDKs. Remember that text left in the Android system clipboard (or copied while auto-clear is **Off**) may be accessible to other apps or keyboards until overwritten or cleared.

---

## 5. Google Play Data Safety Summary
| Category | Collected by Developer? | Shared with Third Parties / SDKs? | Purpose & Notes |
| --- | --- | --- | --- |
| **Personal info — Email address** (via optional Google Drive authorization) | **No** (not sent to developer servers) | Read locally from Google Drive `about.get` (`drive.file` scope) | Optional; used solely on-device to display and manage your connected personal Google Drive backup account |
| **Personal notes, spreadsheets, files, financial records** | **No** | **No** (unless user enables Google Drive or Nearby Share) | Stored locally on device; user controls Drive upload and encrypted LAN sharing |
| **Photos / Videos / Documents picked by user** | **No** | **No** (unless user enables Google Drive or Nearby Share) | Processed locally on device or via user-initiated encrypted LAN Share / Drive backup |
| **Audio (Voice-to-Text)** | **No** | Processed by Android OS Speech provider if online speech recognition is active | Ephemeral speech transcription only; not stored by AG Desk |
| **App info & performance — Diagnostics** (optional ML Kit SDK) | **No** (not sent to developer servers) | Optional Google ML Kit SDK may send limited diagnostics (latency, error codes, device model, per-installation diagnostic IDs) directly to Google | On-device OCR runs locally; see Section 4(2) and [Google's ML Kit Data Safety guide](https://developers.google.com/ml-kit/android-data-disclosure) |
| **Device or other IDs / Analytics / Ad ID / Crash Logs / Location tracking** | **No** (by developer) | No ad/analytics IDs collected by developer; OS/Play diagnostics per device settings; ML Kit per-installation diagnostic IDs per Google's terms | No developer tracking SDKs; `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION` (Android ≤12) are solely OS-mandated for Wi-Fi peer discovery |
| **Network request — Static status file (`app-config.json`)** | **No** (no personal data, files, or device IDs sent) | Standard CDN IP logging by GitHub Pages on HTTPS GET | Anonymous foreground check (≤1x/24h) for signed status, feature flags, update metadata, and policy/terms versions |
| **System Clipboard (Copy & Auto-Clear Check)** | **No** (never logged or sent off-device) | **No** | Local user-initiated Copy (`setPrimaryClip`) and a single on-device equality check when auto-clear fires (see Section 4(9)) |

*\*Exceptions & third-party scope: (1) Fetching `app-config.json` sends no personal data, files, or device IDs, but GitHub Pages’ CDN logs the connecting IP address like any website; (2) optional Nearby Share transfers selected files directly over your local Wi-Fi using encrypted ECDH/HKDF/AES-256-GCM (no internet servers); (3) optional Google Drive Backup & Sync (`drive.file` scope via Google `AuthorizationClient`), Google ML Kit receipt OCR (limited SDK diagnostics to Google), and Voice-to-Text (Android `SpeechRecognizer`) run only when enabled/triggered and follow their respective policies; (4) voluntary support or grievance emails sent to `serviishofficial@gmail.com` are handled solely to respond to and resolve your request (see Section 12); and (5) independent handling/diagnostics by Android OS, Google Play (system crash/ANR reports per your device settings), OEM print services, external browsers, or Share Sheet apps are outside the App and governed by their own policies.*

---

## 6. Data Retention, Deletion & Google Account Revocation
- **Local Data:** Because all primary data is stored locally on your device (along with the non-personal cached `app-config.json` status, revision number, last-checked timestamp, and accepted policy/terms version), data remains until you delete items inside the app (and empty Trash), clear app storage in Android Settings, or uninstall AG Desk.
- **Uninstall Behavior:** Uninstalling the app deletes local app-sandbox databases and encrypted Vault/receipt files, subject to Android OS behavior and any `.vault` exports or Google Drive backups you saved externally.
- **Manually Exported Files:** Delete any files you manually exported (such as `.vault`, `.vaultdocs`, `.zip`, `.pdf`, `.csv`, `.xlsx`, `.docx`, `.md`, `.txt`, `.png`, `.svg`, `.mp4`, `.sql`, `.json`, `.grid.json`, or `.mdag*` files) using your device's Files or Gallery app if you no longer wish to keep them.
- **Withdrawing Consent:** Because the current release operates locally without developer servers, you may withdraw consent at any time by clearing app storage or uninstalling AG Desk, which stops further local processing and erases app-private data on your device (previously exported files remain under your control). If you enabled optional Google Drive Backup & Sync, also disconnect Drive and revoke OAuth access as described below.
- **Google Drive Copies & Access Revocation:** AG Desk has no developer-managed accounts or server-side copies to delete. If you enabled optional Google Drive Backup & Sync, you can remove cloud copies and revoke access at any time by:
  1. Disconnecting Google Drive inside AG Desk;
  2. Deleting the `AG Desk` folder inside your personal Google Drive; and
  3. Revoking AG Desk's OAuth permission from your Google Account at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- **Third-Party Diagnostics & CDN Logs:** We do not receive, store, or have access to Google ML Kit SDK diagnostics, Android OS/Google Play diagnostics, or GitHub Pages CDN IP logs, and therefore cannot delete them on your behalf. They are governed by [Google's Privacy Policy](https://policies.google.com/privacy) and [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) respectively.
- **Support Emails & Full Guide:** To request deletion of a voluntary support/grievance email thread, email `serviishofficial@gmail.com` with subject `Data Deletion Request — AG Desk` (see Section 12). For a standalone step-by-step summary and retention table, see **[Data Deletion Instructions](https://serviish.github.io/ag-desk-legal/DATA_DELETION.html)**.

---

## 7. Children’s Privacy (Strict 18+ Only)
AG Desk is intended **solely for users aged 18 and above** and is **not directed to children or anyone under 18 years of age**. Under India’s Digital Personal Data Protection Act, 2023, a "child" means an individual who has not completed 18 years of age. Do not install or use AG Desk if you are under 18. If we ever learn that personal data of an individual under 18 has been collected through future online features, we will promptly delete it.

---

## 8. India Data Protection (DPDP Act, 2023)
India's Digital Personal Data Protection Act, 2023 is being brought into force in phases under commencement notification **G.S.R. 843(E)**, published **13 November 2025** ([official Gazette PDF](https://egazette.gov.in/WriteReadData/2025/267647.pdf)):
- **Phase 1 (13 November 2025):** Definitions and establishment of the Data Protection Board of India (in force).
- **Phase 2 (13 November 2026):** Consent Manager provisions (in force).
- **Phase 3 (13 May 2027):** Substantive Data Fiduciary obligations, user rights, breach notices, children's data protections, and penalties (scheduled 18 months after publication).

Because AG Desk currently holds no copies of your personal data on developer servers, you exercise direct control over access, correction, export (`.vault`, `.csv`, `.json`, `.pdf`, `.xlsx`, `.docx`), and erasure on your own device and Google Drive. This Policy will be updated as applicable legal provisions commence or if online services (such as advertising, billing, diagnostics, or analytics) are introduced.

---

## 9. International Users (EEA/UK GDPR, US/CCPA & Global Privacy)
If you use AG Desk from outside India — including the European Economic Area (EEA), the United Kingdom, or the United States:
- **No Developer Backend Storage or Data Sales:** Because AG Desk currently stores core data locally (with only an anonymous daily static HTTPS GET for `app-config.json`), we do not receive, store, or process your personal data on developer infrastructure, and we do **not** sell or share personal information for cross-context behavioral advertising (including under the California Consumer Privacy Act / CPRA).
- **Cross-Border Transfers:** Your primary data remains on your device. Cross-border transmission occurs only via the anonymous HTTPS `GET` check for `app-config.json` (standard HTTP metadata/IP processed by GitHub Pages' CDN), or if you explicitly enable optional **Google Drive Backup & Sync** (governed by Google's terms and safeguards), use Android's system **SpeechRecognizer** (governed by your configured speech provider's terms), invoke optional **Google ML Kit** receipt OCR (limited SDK diagnostic metrics sent directly to Google), or share exports through third-party apps.
- **Your Privacy Rights:** Because no developer copies exist, you directly exercise rights of access, rectification, portability/export, and erasure on your device and in your Google Drive. For privacy inquiries or assistance, contact `serviishofficial@gmail.com`.

---

## 10. Third-Party Policies & Open-Source Notices
- [Google Privacy Policy](https://policies.google.com/privacy)
- [Google Terms of Service](https://policies.google.com/terms)
- [Google Play Terms of Service](https://play.google.com/about/play-terms/)
- [Google ML Kit Terms of Service](https://developers.google.com/ml-kit/terms)
- [Android SDK License Agreement](https://developer.android.com/studio/terms.html)
- [Google Drive / Google APIs Terms](https://developers.google.com/terms)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

AG Desk incorporates permissively licensed open-source libraries (Apache 2.0, BSD 3-Clause, MIT, and MIT-style Bouncy Castle notices). Full attributions and license texts for bundled open-source libraries and standard UI icons (such as Google Material Icons — Apache License 2.0) are viewable offline inside the app under **About Me → Open-Source Licenses** and from the collapsible **Third-Party Policies & Licenses** section on the consent/policy screen. All third-party product names, logos, and trademarks referenced in the App or documentation belong to their respective owners and are used solely for identification or compatibility without implying affiliation or endorsement (see Terms Section 12).

**External Links & Unsupported / Revoked Libraries:** Third-party policy URLs may move or break over time; if a link stops working, please refer to that provider's current official website (and feel free to report broken links to `serviishofficial@gmail.com`). If a third-party SDK, API, or open-source library is deprecated, archived, unsupported, or has its access/license revoked, we may update, replace, or disable the affected feature — or place the App in read-only mode / discontinue the App if required for legal, licensing, security, or platform-policy reasons (see Terms Section 12).

---

## 11. Policy Updates, Minor vs. Material Changes & Versioning
This Privacy Policy is **Version 4.2** (matching the in-app policy version). Your acceptance timestamp is saved locally on your device. Future releases may introduce optional paid features/subscriptions (Google Play Billing), advertisements, crash/diagnostic reporting, or analytics — and may change pricing/tiers, modify, suspend, or discontinue existing features (including paid features), or remove the App or any future developer-managed account where required by law, platform policy, or business decision (subject to mandatory law and Google Play policies).
- **Minor Updates (e.g., typo fixes, clarifications, formatting):** We update `policyVersion` in `app-config.json` and the Effective Date above; your continued use of AG Desk after posting constitutes acceptance of non-material edits. (During early-access beta testing, we may occasionally raise `minRequiredPolicyVersion` as well to keep testers aligned on the latest version.)
- **Material Changes (e.g., new data collection, SDKs, ad networks, or legal-basis changes):** Before any material change takes effect for active processing, we update this Policy, raise `minRequiredPolicyVersion` in the signed `app-config.json`, and update Google Play Data Safety declarations. When online, AG Desk prompts you for **affirmative re-consent** (via `app-config.json`, with or without a new App release) before creating or editing new items; existing data always remains viewable and exportable offline.
- **Offline Delivery & User Review:** While we make reasonable efforts to surface policy update prompts in-app via `app-config.json`, delivery may be delayed or unavailable if your device is offline, network access is blocked, or due to temporary technical issues. Please periodically review the latest Privacy Policy and Terms at [https://serviish.github.io/ag-desk-legal/](https://serviish.github.io/ag-desk-legal/). Before updating to a release with material changes, please export any local data you wish to keep (via **More → Backup** or in-app export tools) or uninstall the App if you do not agree to the updated Policy.

---

## 12. Grievance Officer, SLA & Contact
In accordance with the **Digital Personal Data Protection Act, 2023 (India)** and the **Information Technology (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021**:
- **Grievance Officer / Developer:** Ashish  
- **Email:** `serviishofficial@gmail.com`  
- **Support Email Data Handling:** If you email `serviishofficial@gmail.com` for support, privacy inquiries, or grievances, we use your email address, message, and any attachments solely to respond to and resolve your request, and delete them once no longer needed (or as required by applicable law).
- **Physical Address:** AG Desk is published by an individual developer without a public physical office. All official correspondence and privacy/grievance requests are handled electronically via email. (Where required by platform rules, Google Play may separately display developer verification details on the store listing.)  
- **Response Timeline:** We acknowledge grievances **within 24 hours** and resolve them **within 15 days** of receipt.
- **Governing Law & Severability:** This Policy and any disputes arising from it are governed by the laws of **India**, subject to the exclusive jurisdiction of the competent courts in **Sonipat, Haryana, India** (see our [Terms and Conditions](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html)). If any provision is found invalid or unenforceable, the remaining provisions remain in full effect.

These contact details are also listed on the official Google Play Store listing and inside **About Me**.

---
© 2026–2027 Ashish. All rights reserved.
