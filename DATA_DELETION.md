# AG Desk — Data Deletion Instructions

**App Name:** AG Desk (`dev.aashishgahlawat.desk`)  
**Developer:** Ashish  
**Contact / Grievance Email:** `serviishofficial@gmail.com`  
**Last Updated:** January 2, 2027

AG Desk is an offline-first Android app with **no user accounts, no sign-up flow, and no developer-operated databases or cloud servers**. Because all primary data lives on your device (or inside your personal Google Drive only if you enable optional backup/sync), **you can delete your data directly at any time** using the steps below.

---

## How to Delete Your Data

### 1. Delete Data Stored on Your Device
- **Delete specific items:** Delete notes, sheets, diary entries, drawings, expenses, or Vault files & entries inside **AG Desk**, then empty **Trash** (if applicable).
- **Delete all local app data:** Open **Android Settings → Apps → AG Desk → Storage & cache → Clear storage**.
- **Remove the app completely:** **Uninstall AG Desk** from your device. This deletes local app-sandbox databases, encrypted Vault/receipt files, preferences, and temporary view caches (subject to Android OS behavior).

### 2. Delete Optional Google Drive Backups & Revoke Access
If you enabled optional Google Drive Backup & Sync (`drive.file` scope):
1. Open **AG Desk → More → Backup** and **disconnect** Google Drive.
2. Open your personal **Google Drive** and permanently delete the **`AG Desk`** folder (and empty Drive Trash).
3. Revoke AG Desk’s Google OAuth permission at **[myaccount.google.com/permissions](https://myaccount.google.com/permissions)**.

### 3. Delete Manually Exported Files
Any files you manually exported outside the app (such as `.vault`, `.vaultdocs`, `.zip`, `.pdf`, `.csv`, `.xlsx`, `.docx`, `.md`, `.txt`, `.png`, `.svg`, `.mp4`, `.sql`, `.json`, `.grid.json`, or `.mdag*` files) remain under your control. Delete them using your device’s **Files** or **Gallery** app.

### 4. Request Deletion of Support Emails (If Any)
If you previously emailed `serviishofficial@gmail.com` for support, privacy questions, or grievances, you may request deletion of that email thread by emailing **`serviishofficial@gmail.com`** with the subject **`Data Deletion Request — AG Desk`**. Requests are acknowledged within **24 hours** and resolved within **15 days**.

---

## Summary of Data Deleted, Kept & Retention Periods

| Data Type | Where It Is Stored | How It Is Deleted | Retention Period |
| --- | --- | --- | --- |
| **Notes, sheets, diary, drawings, flowcharts, expenses, Vault files & entries** | On your device only (protected sections encrypted with SQLCipher / AES-256-GCM) | In-app delete + empty Trash, **Clear storage**, or **Uninstall** | Kept only on your device until you delete it |
| **Personal Range Calculator entries (`More → Monthly Calc`)** | Device memory (RAM) only — **not** written to disk or backups | Delete individual item, **Clear All**, **Move to Expenses / Convert to Sheet**, or close the app | Ephemeral (in-memory only until cleared or app exits) |
| **Sheet Review drafts & copied review images (non-protected sheets only)** | On your device only (`sheet_review_drafts_v1`, `filesDir/review_images/`; unencrypted; excluded from `.vault` backups) | **Done & Discard** in Review Sheet, **Clear storage**, or **Uninstall** | Kept locally until discarded, overwritten by a newer draft on the same workbook, or cleared |
| **Cached `app-config.json` status, revision & policy acceptance state** | On your device only (non-personal metadata) | **Clear storage** or **Uninstall** | Kept locally until overwritten or cleared |
| **Temporary decrypted view & export cache (`cacheDir/secure_view_tmp/`)** | On your device (private app cache) | Deleted after export completes, on session lock, next app startup, **Clear storage**, or **Uninstall** | Temporary (if force-killed mid-operation, cleared on next launch or cache wipe) |
| **Optional Google Drive backups** | Your personal Google Drive (`AG Desk` folder) | Disconnect in app + delete the `AG Desk` folder in Google Drive + revoke OAuth access | Controlled solely by you in Google Drive |
| **Manually exported files** | Your device’s Files / Gallery / chosen location | Delete manually via Files or Gallery app | Controlled solely by you |
| **Optional ML Kit receipt OCR SDK diagnostics** | Handled by Google (device info, app info, per-installation IDs for diagnostics/analytics — **not** images or recognized text) | Not stored by developer; cannot be deleted by developer; governed by [Google’s Privacy Policy](https://policies.google.com/privacy) | Per Google’s retention policies |
| **Anonymous `app-config.json` HTTP request logs (IP address)** | GitHub Pages CDN (no personal app data, files, or device IDs sent) | Not stored by developer; cannot be deleted by developer; governed by [GitHub’s Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) | Per GitHub’s standard CDN log retention |
| **Voluntary support / grievance emails** | Developer mailbox (`serviishofficial@gmail.com`) | Email `serviishofficial@gmail.com` to request deletion | Retained only as long as needed to resolve your request (or as required by applicable law) |

### Third-Party Diagnostics & CDN Logs (No Developer Access)
- **Google ML Kit receipt OCR (`play-services-mlkit-text-recognition`):** Receipt images and recognized text are processed on-device and are not sent to Google or the developer. Limited SDK diagnostic/utilization metrics (device info, app info, API latency/errors, and per-installation diagnostic IDs) are sent directly to Google by the SDK, and there is no in-app opt-out toggle. Because the developer does not receive, store, or have access to these records, **we cannot delete them on your behalf**.
  - *To stop future ML Kit diagnostics from AG Desk:* Avoid using the optional receipt OCR feature, or uninstall AG Desk.
  - *For existing data held by Google:* Use Google’s privacy controls and request options described in [Google’s Privacy Policy](https://policies.google.com/privacy) and [Google ML Kit Terms of Service](https://developers.google.com/ml-kit/terms).
- **Android OS & Google Play diagnostics:** System-level crash/ANR or usage diagnostics operate independently outside AG Desk based on your device settings and [Google’s Privacy Policy](https://policies.google.com/privacy).
- **GitHub Pages CDN logs (`app-config.json`):** When online, the app makes an anonymous check (at most once every 24 hours) sending no personal app data, files, or device IDs. Like any website, GitHub Pages’ CDN logs the connecting IP address. The developer has no access to these logs and cannot delete them on your behalf; they are governed by [GitHub’s Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

---

## Related Documents
- **[Privacy Policy (v4.2)](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html)**
- **[Terms and Conditions (v4.2)](https://serviish.github.io/ag-desk-legal/TERMS_AND_CONDITIONS.html)**
- **[AG Desk Legal Hub](https://serviish.github.io/ag-desk-legal/)**

© 2026–2027 Ashish. All rights reserved.
