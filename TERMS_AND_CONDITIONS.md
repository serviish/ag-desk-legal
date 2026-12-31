# Terms and Conditions — AG Desk

**Application Name:** AG Desk  
**Android Package ID:** `dev.aashishgahlawat.desk`  
**Developer:** Ashish  
**Terms Version:** 4.0  
**Effective Date:** December 31, 2026  
**Last Updated:** December 31, 2026  
**Copyright:** © 2026 Ashish. All rights reserved.

> **Companion Links:** [Legal Hub](https://serviish.github.io/ag-desk-legal/) · [Privacy Policy](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html) · [Data Deletion](https://serviish.github.io/ag-desk-legal/DATA_DELETION.html)

> **Early-Access / Beta Notice:** This release of **AG Desk** is an early-access **beta** provided on a best-effort, **"as-is"** basis for testing and feedback. While we strive for stability, it may contain bugs, crashes, calculation issues, or unexpected behavior. Please maintain independent backups/exports of important records and data before and during beta testing.

By downloading, installing, or using **AG Desk** ("the App"), you enter into a binding agreement with **Ashish** ("Developer", "Publisher", "we", "us", or "our") and agree to these Terms and Conditions, our [Privacy Policy](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html), and applicable third-party policies and open-source licenses referenced below.

---

## 1. Eligibility (Strict 18+ Only) & Third-Party Authorization
- **Minimum Age (18+):** AG Desk is intended **strictly for individuals aged 18 years and older**. By checking the confirmation box on launch and using the App, you represent and warrant that you are **at least 18 years old** and legally competent to enter into these Terms. If you are under 18, do not install or use AG Desk.
- **Third-Party Data Authorization:** If you store, track, share, or process records, contact details, financial splits, exam responses, or documents belonging to another person (for example, in the People Directory, Shared Balances, Vault Files, or Question Papers/Flashcards), you confirm you have their explicit authorization and lawful basis to do so.
- **Third-Party Policies:** By accepting these Terms, you also acknowledge and agree to review and comply with applicable terms and privacy policies of third-party services, platform diagnostics, and SDKs used by features you enable (listed in the collapsible **Third-Party Policies & Licenses** section, with external links opening in your browser and bundled open-source license texts viewable offline).

---

## 2. User Content Ownership & App License Grant
- **Your Content:** You retain full ownership and intellectual property rights in the notes, spreadsheets, drawings, flowcharts, files, receipts, photos, exams, flashcards, and records you import, create, or store in AG Desk.
- **App License:** The Developer retains all rights, title, and interest in AG Desk's source code, design, UI, branding, and proprietary assets. Subject to your compliance with these Terms, we grant you a limited, non-exclusive, non-transferable, revocable license to install and use AG Desk strictly for lawful **personal, household, non-commercial, and educational use** (including assisting family or friends without charging a fee) on Android devices you own or control. You may not use the App for commercial resale or paid service-bureau operations without prior written permission, and you may not copy, resell, redistribute, reverse engineer, decompile, or extract the App's proprietary code except as expressly permitted by applicable law or applicable open-source licenses.

---

## 3. Personal Utility Only — Not a Payment, UPI, Commercial, GST, Tax, or Legal Service
**READ CAREFULLY BEFORE USING EXPENSE, ATTACHMENT, SHARED BALANCE, OR REPORT FEATURES:**
- AG Desk is strictly a **personal note-taking and personal expense/ledger organization utility**. It is **NOT** intended or permitted for companies, commercial bookkeeping, generating statutory business/tax/GST invoices, or maintaining statutory books of account, and it is **NOT** certified accounting software, tax-filing software, banking software, lending software, or legal/financial advice.
- Business/company, employee ID, and **GSTIN / Tax-ID** fields are not offered in the UI; any legacy nullable reference field retained for compatibility is strictly a **manual personal reference note** and does **not** make any export a valid or statutory tax/GST invoice. Optional starting templates (such as One-Time Expense templates) are personal layout suggestions only — not official or statutory forms, and not accounting, audit, tax, or legal advice.
- AG Desk is **NOT** a bank, wallet, lender, **UPI app**, NPCI-affiliated service, payment app, or payment processor — it **does not offer credit/lending and does not execute, initiate, process, or verify actual money transfers or legal payment transactions**.
- **No Government or Third-Party Financial Affiliation:** AG Desk (including Expenses, Sheets, Attachments, One-Time Expenses, Shared Balances/People, Question Papers, Flashcards, and reports) is an independent **personal, non-commercial utility app** with **no affiliation, endorsement, sponsorship, or integration** with any government agency, tax authority, bank, payment network, UPI provider, financial institution, third-party financial application, or educational board/institution.
- **Activity Log (Best-Effort, Not a Legal Audit Trail & Never 100% Tamper-Proof):** Certain expense, attachment, split, budget, recurring, category, one-time expense, and backup-restore actions are recorded locally on-device in a best-effort **SHA-256 hash-chained Activity Log**. We aim to keep this log accurate and useful, **but the Activity Log and its "Verify Chain" check are personal convenience features only — they are NOT legally binding, certified, forensic, statutory, or admissible audit proof**, and they may contain **omissions, bugs, sequencing discrepancies, incomplete snapshots, false positives/negatives, or gaps** (for example, due to software defects, crashes, schema migrations, interrupted writes, or legacy records). **Offline app logs can be tampered with and are never 100% tamper-proof** — local hash chaining only attempts to detect single-row edits or deletions inside the local database and cannot prevent device clock changes, rooted OS tampering, or database replacement outside the App. During an **in-app `.vault` backup restore**, AG Desk preserves existing on-device Activity Log entries (rather than rolling them back) and appends a `BACKUP_RESTORED` summary entry listing what was loaded and any local items removed/replaced. **Uninstalling the App, clearing app data, factory-resetting, or switching devices is solely your action and responsibility**; after an uninstall/wipe, the App can only continue from whatever is present inside a restored backup archive. You are solely responsible for maintaining independent backups/exports and complying with any applicable record-keeping laws. Any exported Activity Log file (such as `.xlsx`) is an **unencrypted** static copy that sits outside the on-device hash chain once exported and can be freely edited by anyone.
- The Developer is **not** a Chartered Accountant, certified public accountant, financial planner, tax consultant, auditor, or lawyer.
- Automated calculations, spreadsheet formulas (`Sheet`), chart totals, expense splits, shared balances, PDF/CSV/Excel (`.xlsx`) exports, and on-device **ML Kit OCR receipt extractions** may contain rounding differences, formula misconfigurations, formatting flaws, or optical recognition errors. Selected currency symbols (`INR`, `USD`, `EUR`, etc.) are strictly for **display formatting only** — AG Desk does **not** fetch live exchange rates or convert saved amounts.
- **No Liability for Rejection or Authenticity:** You are **solely responsible** for verifying all PDFs, annotated or unlocked PDF copies, numbers, dates, calculations, and primary receipts before relying on them. Subject to Section 11, the Developer shall have **no liability whatsoever** if any government office, tax authority, court, bank, employer, auditor, educational institution, or third party **rejects, disputes, questions, or deems inauthentic or non-compliant** any PDF, CSV, spreadsheet, report, exam/card file, backup, or record created, processed, or exported by AG Desk.

---

## 4. Local-First App — Changing Laws & Country-Specific Compliance
Because AG Desk processes data locally without live regulatory feeds (making only an anonymous daily check of a signed static `app-config.json` for app status, updates, and policy versions), it cannot detect, track, or enforce future legal changes, updated tax/accounting/GST rules, privacy mandates, educational standards, or country-specific regulations. **You are solely responsible for staying informed of and complying with all current, updated, and applicable local, state, national, and international laws, regulations, and submission standards in your jurisdiction** when creating, modifying, storing, sharing, or relying on records in the App.

---

## 5. Limitation of Liability for Data Loss, Bugs, Corruption, Forgotten Credentials & Device Risks
**SUBJECT TO SECTION 11 (INCLUDING THE LIABILITY CAP AND MANDATORY STATUTORY CONSUMER RIGHTS CARVE-OUT), AND TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE DEVELOPER SHALL NOT BE LIABLE FOR ANY DATA LOSS, CORRUPTION, ALTERATION, OR INACCESSIBILITY WHATSOEVER, INCLUDING:**
1. **Software Bugs, Crashes, App Updates & File Corruption (Original & New Files):** Software defects, bugs, app updates, unexpected crashes, calculation/sync errors, interrupted writes, failed migrations, encryption/decryption issues affecting in-app or backup data, PDF unlock/annotation export issues, or faulty imports/exports may corrupt, overwrite, truncate, or permanently lose **either original files you import into AG Desk or newly created/edited in-app records and exported files**. Always keep independent copies of important original documents outside AG Desk.
   - **Backup & Export Verification (Best-Effort):** `.vault` / `.vaultdocs` archives, local `.zip` exports, Google Drive backups/sync, and exports are provided on a best-effort basis and may occasionally be incomplete, omit or miss files, become corrupt or unrecoverable (for example, due to software bugs, interrupted writes, encryption/decryption errors, import/export issues, storage limits, or archive size caps), or fail to restore cleanly. Only **full `.vault` backups** are restorable via **Restore .vault**; per-section `.vault` archives (`Protected Notes`, `Expenses`, `Vault`) and `App Data` `.zip` archives are **export-only** for manual reference. Always verify that all your important records and files are present and retrievable in your backup — and separately export or save individual files manually outside AG Desk before deleting originals, updating, resetting, or uninstalling.
2. **Forgotten PINs & Recovery Codes:** Vault, Vault Entries (Logins & Notes / legacy Secrets), Protected Notes, Expenses, Attachments, One-Time Expenses, Activity Log, and `.vault` / `.vaultdocs` backups use zero-knowledge client-side cryptography. **We cannot reset your PIN, decrypt your database, or recover `.vault` files if you lose your PIN/Backup PIN and Recovery Code.**
   - **On-Device Strength Estimates (No Approval or Certification):** Any password-strength label, score, or weak-login count shown in the Vault or Reports is computed locally in memory only while the Vault is unlocked using basic length and character-mix heuristics. The Developer cannot read your entries, and such indicators are informational only — they are **not** a security audit, approval, guarantee, certification, or breach check, and must not be relied upon for legal, regulatory, or professional compliance.
   - **Legal Requests & Lawful Orders:** Because AG Desk cannot access or decrypt your data, any lawful order, subpoena, tax inquiry, or regulatory request applies directly to you. You are solely responsible for complying with applicable laws, including exporting or providing access to your own records where legally required.
3. **Uninstall, Wipe, Theft, Hardware Failure & OS Issues:** Uninstalling AG Desk, factory-resetting your phone, Android OS updates, flash/storage corruption, battery exhaustion during writes, or device loss/theft can permanently destroy local data if you do not maintain verified external backups.
4. **Unencrypted Workspace Areas & PDF Studio Copies:** Regular Notes, Sheets, Drawings, Flowcharts, Cards, Question Papers, Events, Grids, and Diary entries (`public.db`) and standard exports (`.zip`, `.pdf`, `.csv`, `.xlsx`, `.docx`, `.png`, `.svg`, `.mp4`, `.sql`, `.json`, `.grid.json`, `.mdag*`) are **unencrypted**. PDF Studio stores imported PDFs as separate app copies (`filesDir/pdf_studio/`); moving a PDF to Protected gates it in the UI behind PIN/Biometrics without `MDFENC1`/SQLCipher re-encryption, retaining only the PDF's own password if present. You assume full risk if unauthorized persons access your unlocked phone or exported files.
5. **UI Visibility Toggles (Show Protected Notes / Show Vault):** Settings includes optional **Show Protected Notes** and **Show Vault** toggles (both enabled by default). Disabling a toggle only hides the corresponding cards, tabs, search entries, and share-picker options in the App interface until you re-enable it. These toggles do **not** delete data, do **not** provide extra encryption or legal protection, do **not** satisfy or excuse any lawful request or disclosure obligation, and serve **no legal, statutory, or concealment purpose** — both sections remain stored encrypted on-device behind your Master PIN/Biometrics.
6. **Cloud & Google Drive Risk:** The Developer is not responsible for failed Drive uploads/syncs, Drive quota exhaustion, deleted Drive files, Google account suspension, or third-party cloud outages.
7. **Scheduled Reminders & Phone Clock Shortcut:** Notification timing and WorkManager sync depend on Android OEM power-saving modes, Doze restrictions, permission revocations, and network state; AG Desk must **not** be relied upon for life-critical, medical, or emergency alarms. The `"Phone Clock"` button only opens your device's system Clock app (no `SET_ALARM` permission is used).
8. **System Clipboard Exposure:** When you tap **Copy** inside AG Desk (including passwords, recovery codes, or spreadsheet Secret cells), the text is placed in the Android system clipboard where other apps, keyboards, or OS clipboard-history features may read it until overwritten or cleared. Sensitive copies (**Vault Entries**, **Recovery Code**, and **Spreadsheet Secret cells**) apply Android's `EXTRA_IS_SENSITIVE` flag (Android 13+) and a configurable auto-clear timer (default 30 seconds); if you turn auto-clear off, you are responsible for clearing the clipboard.

---

## 6. Software Changes, Discontinued Features, Suspension & Removal (Incl. Paid Features)
You explicitly acknowledge and agree that:
- **Evolving Features & Pricing:** AG Desk is continuously evolving. Future app updates **may add, modify, replace, limit, deprecate, change pricing/tiers for, move behind a different tier, remove, or discontinue** any feature, tool, database schema, export structure, spreadsheet formula behavior, or file format (including `.vault`, `.vaultdocs`, `.json`, `.mdagexam`, `.mdagresp`, `.mdagcards`, `.mdagcardresp`, and `.mdagpack`) — **including features that were previously free or previously paid for** — and may add new free or paid features at any time.
- **Suspension, Termination & App Removal (Including Paid Apps/Features):** While AG Desk currently has no developer-managed user accounts, the Developer (or the distribution platform, such as Google Play) may **suspend, restrict, terminate, delist, or permanently remove** the App, access to specific features, or any future developer-managed account — **even if you have paid for the App, a feature, or a subscription** — if required or requested by law, court order, government or regulatory authority, Google Play/platform policy, suspected violation of these Terms or the Acceptable Use Policy, security/abuse risks, or if the Developer decides to discontinue the App. Any such action is subject to mandatory applicable law and Google Play Billing cancellation/refund policies (such as cancelling future auto-renewals where applicable). Removing the App from a store does not remotely erase offline local data already stored on your device.
- **Remote Status Check, Read-Only Mode & Feature Switches:** When online, AG Desk performs a lightweight anonymous check (at most once per 24 hours) of a cryptographically signed static `app-config.json` hosted on GitHub Pages. For legal/compliance reasons, security updates, maintenance, or discontinuation, that signed config may disable specific features (including creating/editing in Expenses or Vault), pause automatic Google Drive cloud sync uploads, or place the App into **read-only mode**. While in read-only mode (or while awaiting required acceptance of a material policy/terms update), **viewing existing data and manual local backup/export remain available**, while creating or editing new items is paused. You can tap **Check again** on the status banner after a fix or recovery.
- **No Guaranteed Perpetual Availability or Backward Compatibility:** Unless expressly required by mandatory applicable law or Google Play policies, there is no guarantee that any specific feature (whether paid or free) will remain available indefinitely. Newer releases may require mandatory migrations or may become **incompatible with older backup files, legacy app versions, or older exports**. Downgrading or restoring archives across incompatible major versions may fail or cause partial data loss.
- **Keep Independent Copies:** We reserve the right to change minimum supported Android versions (`minSdk`), update permissions, remove third-party integrations (such as Google Drive or ML Kit), or discontinue the App or any feature at any time. **Always keep independent copies of original documents and export human-readable copies (`.csv`, `.pdf`, `.docx`, `.xlsx`, decrypted Vault files) alongside `.vault` backups before major updates.**

---

## 7. Future Monetization, Ads & Diagnostic Features (Not Active in Current Release)
In the **current release**, AG Desk contains **no advertisements, no in-app purchases/subscriptions, and no developer crash-reporting or analytics SDKs**. However, future releases may introduce:
- **Optional Paid Features, Subscriptions, or In-App Purchases** (processed via Google Play Billing under Google Play Terms; pricing, renewal, cancellation, and refund rules will follow Google Play policies and be disclosed before purchase);
- **Advertisements** (provided by third-party ad networks under their own privacy policies and consent prompts where required);
- **Crash Reporting / Diagnostic Telemetry / Analytics** (to diagnose crashes and improve stability).

Before any ads, paid features, or developer crash-reporting/analytics SDKs are activated, the [Privacy Policy](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html), these Terms, their version numbers, and Google Play Data Safety declarations will be updated, and material changes may require your fresh acceptance.

---

## 8. Acceptable Use Policy (Strict Prohibitions)
You agree that you will **not** use AG Desk to store, encrypt, process, export, or distribute:
- Child Sexual Abuse Material (CSAM) or any exploitation of minors;
- Non-consensual intimate or sexual imagery;
- Terrorism, extremism, violence incitement, or malware;
- Fraudulent financial records, impersonation, forgery, unauthorized alteration of official, financial, or tax records, counterfeit financial/tax documents, money-laundering records, or material violating applicable law;
- Content that infringes third-party copyrights, trademarks, trade secrets, or privacy rights.

You are **solely and exclusively responsible** for all content you import, enter, export, print, present, or transmit via encrypted Nearby LAN Share, messaging/email intents, or Google Drive. Always verify external URLs or links before opening them.

- **Stopping Active Shares (Best-Effort) & Presentation Confirmation:** In **More → Share**, transfers require matching a random **6-digit pairing PIN** (5-attempt cap) before beginning; if you choose to enable **Auto-accept all** (off by default), all files in that paired batch are accepted automatically without per-file prompts. You can stop an in-progress Nearby Share transfer at any time. AG Desk makes reasonable, best-effort attempts to close the connection and stop further sending, **but cannot guarantee instant cancellation or prevent/recall bytes or files that have already been transmitted or received on the peer device** (due to network buffering, OS scheduling, or peer behavior). Before each **Presentation Mode** session, you must confirm that you have reviewed the selected items and that they contain no sensitive, unauthorized, illegal, or harmful content; once displayed on screen, AG Desk cannot control screenshots, photos, or recording by viewers.

---

## 9. No Security Guarantee Against Compromised Devices
While AG Desk implements standard cryptography (`SQLCipher (AES-256)`, `AES-256-GCM`, `PBKDF2WithHmacSHA256`, ephemeral `ECDH P-256` + `HKDF-SHA256` for Nearby LAN Share, and `FLAG_SECURE`), no consumer mobile software can guarantee security against rooted/bootloader-unlocked devices, malicious accessibility/overlay apps, hardware extraction tools on unlocked states, compromised OS kernels, or physical observation.

---

## 10. Disclaimer of Warranties
THE APPLICATION AND ALL DOCUMENTATION, TEMPLATES, AND SAMPLE DATA ARE PROVIDED **"AS IS"** AND **"AS AVAILABLE"**, WITH ALL FAULTS AND WITHOUT WARRANTIES OF ANY KIND, WHETHER EXPRESS, IMPLIED, OR STATUTORY, INCLUDING ANY IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, RELIABILITY, NON-INFRINGEMENT, UNINTERRUPTED OPERATION, OR DATA PRESERVATION.

---

## 11. Limitation of Liability, Consumer Rights Carve-Out & Indemnification
- **Exclusion of Damages:** TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT SHALL THE DEVELOPER (ASHISH) BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES — INCLUDING LOSS OR CORRUPTION OF ORIGINAL OR NEW DATA, LOSS OF PROFITS, TAX PENALTIES, BUSINESS INTERRUPTION, REGULATORY FINES, DISCONTINUATION OF FEATURES (FREE OR PAID), REJECTION OF EXPORTED RECORDS BY ANY GOVERNMENT OR THIRD PARTY, OR HARDWARE DAMAGE — ARISING OUT OF OR RELATING TO THE USE OR INABILITY TO USE AG DESK, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.
- **Liability Cap:** WHERE LIABILITY CANNOT LEGALLY BE EXCLUDED, THE DEVELOPER’S TOTAL AGGREGATE LIABILITY FOR ALL CLAIMS COMBINED SHALL NOT EXCEED THE GREATER OF **INR 100 (OR USD 1)** OR THE ACTUAL FEE YOU PAID DIRECTLY TO THE DEVELOPER FOR THE APPLICATION IN THE **12 MONTHS** PRECEDING THE CLAIM (MEANING **INR 100 / USD 1** FOR FREE INSTALLATIONS).
- **Mandatory Statutory Consumer Rights Carve-Out:** Nothing in these Terms limits, waives, or excludes any statutory consumer rights or liability that cannot legally be excluded under mandatory applicable law (including, where applicable, India's Consumer Protection Act, 2019, or liability for fraud or willful misconduct where non-excludable).
- **Indemnification:** To the extent permitted by applicable law, you agree to defend, indemnify, and hold harmless the Developer from any claims, losses, liabilities, fines, damages, or legal costs arising out of your content, your violation of these Terms or applicable laws (including tax, copyright, and privacy laws), your reliance on unverified app outputs, or your sharing of files with third parties.

---

## 12. Third-Party Services, Policies, Open-Source Software & Export Compliance
By accepting these Terms, you acknowledge and agree to be bound by the applicable terms and privacy policies of third-party services and SDKs integrated into features you use:
- [Google Privacy Policy](https://policies.google.com/privacy)
- [Google Terms of Service](https://policies.google.com/terms)
- [Google Play Terms of Service](https://play.google.com/about/play-terms/)
- [Google ML Kit Terms of Service](https://developers.google.com/ml-kit/terms)
- [Android SDK License Agreement](https://developer.android.com/studio/terms.html)
- [Google Drive API / Google APIs Terms](https://developers.google.com/terms)
- [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement)
- **Open-Source Libraries:** AG Desk incorporates permissively licensed open-source libraries (Apache 2.0, BSD 3-Clause, MIT, and MIT-style Bouncy Castle notices). Full attributions and license texts are viewable offline under **About Me → Open-Source Licenses** and from the collapsible **Third-Party Policies & Licenses** section.
- **External Links & Browser Disclaimer:** Links to these Terms, our Privacy Policy, third-party policies, and external websites you tap inside AG Desk open in your device's default external web browser (no internal WebView). We do not host, monitor, endorse, or verify external websites and are not responsible for their content, availability, diagnostics, or privacy practices.
- **Export Control & Sanctions:** Because AG Desk includes cryptographic functionality, you agree to comply with all applicable export control, import, and trade sanctions laws (including Indian export rules and U.S. export administration regulations where applicable) when downloading, using, or re-exporting the App.

The Developer does not control and is not responsible for the availability, policies, data practices, or actions of third-party providers or system services (including Android OS `SpeechRecognizer` and Google Play diagnostics).

- **Deprecated, Unsupported, or Revoked Libraries & SDKs:** Third-party or open-source libraries, SDKs, or APIs used by AG Desk may become deprecated, archived, unsupported, or have their access or license revoked upstream. Subject to mandatory applicable law and platform security requirements, the Developer may continue using a compatible version, update or replace the dependency, disable the affected feature, place the App into read-only mode via `app-config.json`, or **suspend, stop, or discontinue the App** (including delisting it) if required due to license revocation, security risk, legal obligation, or platform policy. Where technically feasible, existing local data remains viewable and exportable offline.
- **Broken or Moved Policy Links:** External third-party policy links are provided for convenience and may change or break without notice. A broken link does not affect the validity of these Terms or waive the applicable provider's current official terms and privacy policy; please refer to the provider's official website and report broken links to `serviishofficial@gmail.com`.

---

## 13. Governing Law, Venue, Boilerplate & Grievance Officer
- **Governing Law & Exclusive Venue:** These Terms are governed by the laws of **India**, without regard to conflict-of-law principles, and any dispute shall be subject to the exclusive jurisdiction of the competent courts in **Sonipat, Haryana, India**.
- **Updates to Terms (Minor vs. Material) & Offline Delivery:** We may update these Terms and the Privacy Policy from time to time, with the latest version and effective date posted on our hosted legal page ([https://serviish.github.io/ag-desk-legal/](https://serviish.github.io/ag-desk-legal/)). While we make reasonable efforts to surface update prompts in-app via the signed static `app-config.json` check, delivery may be delayed or unavailable if your device is offline, network access is blocked, or due to temporary technical issues. Please periodically review the latest Terms and Privacy Policy at the hosted URL. Minor clarifications or typographical updates increment `termsVersion` and apply with continued use after posting. Material changes affecting your rights, obligations, or data handling raise `minRequiredTermsVersion` in the signed `app-config.json` and require affirmative re-acceptance before creating or editing new items (existing data remains viewable and exportable offline via **More → Backup**). If you do not agree with an updated version, export any local data you wish to keep and uninstall the App.
- **Force Majeure:** The Developer is not liable for failure or delay caused by events beyond reasonable control (OS/platform changes, cloud/network outages, natural disasters, or governmental actions).
- **Severability & No Waiver:** If any provision is held invalid or unenforceable, the remaining provisions remain in full force. Failure to enforce any right or provision is not a waiver of that right.
- **Assignment:** You may not assign these Terms; the Developer may assign these Terms and the App in connection with a merger, acquisition, or transfer of the App.
- **Survival:** Sections relating to disclaimers, warranties, data loss, ownership, acceptable use, limitation of liability, indemnification, governing law, and general terms (including Sections 2, 3, 5, 8, 9, 10, 11, 12, and 13) survive termination, discontinuation, or uninstallation of the App.
- **Entire Agreement:** These Terms, together with the [Privacy Policy](https://serviish.github.io/ag-desk-legal/PRIVACY_POLICY.html) and applicable Third-Party Policies/Licenses, form the entire agreement between you and the Developer regarding AG Desk.
- **Grievance Officer / Developer:** Ashish  
- **Email:** `serviishofficial@gmail.com`  
- **Physical Address:** Individual developer without a public physical office; official correspondence is handled electronically via email. (Where required by platform rules, Google Play may separately display developer verification details on the store listing.)  
- **Response Timeline:** We acknowledge grievances **within 24 hours** and resolve them **within 15 days** of receipt.

These contact details are also listed on the official Google Play Store listing and inside **About Me**.

---
© 2026 Ashish. All rights reserved.
