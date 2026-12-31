# Pill Reminderz

**A patient-facing SMART on FHIR medication reminder & adherence app.**
Reminders follow the Universal Medication Schedule (IOM). Doses are confirmed by **touch or voice**, by the **patient or a linked family member**, and adherence can be shared as a report with a physician of the patient's choice.

> **Status:** Working front-end prototype (installable PWA) · v0.19 · Data schema v4
> **Last updated:** June 2026
> **Audience:** internal review & hands-on testing

---

## Table of contents

1. [What it does](#what-it-does)
2. [The four design pillars](#the-four-design-pillars)
3. [Deliverables in this project](#deliverables-in-this-project)
4. [Run, deploy & install](#run-deploy--install)
5. [How it works (architecture)](#how-it-works-architecture)
6. [Clinical & health-literacy basis](#clinical--health-literacy-basis)
7. [Privacy, HIPAA & disclaimers](#privacy-hipaa--disclaimers)
8. [Known limitations (it's a prototype)](#known-limitations-its-a-prototype)
9. [Path to production](#path-to-production)
10. [Changelog](#changelog)

---

## What it does

The whole app is one loop: **get the meds → remind → verify → report.**

- **Connect & reconcile** — a simulated SMART on FHIR sign-in pulls an active medication list (RxNorm-coded sample data), then the patient confirms what they're taking and adjusts times.
- **Remind on a universal schedule** — every medicine is scheduled to one of the four Universal Medication Schedule (UMS) intervals: **morning, noon, evening, bedtime.**
- **Verify by time period** — the app asks **"Did you take all your morning/noon/evening/bedtime medicines?"** *Yes* confirms the whole period in one tap; *No / "I missed some"* opens a picker where the patient or family chooses exactly which ones were **not** taken (the rest are recorded as taken). If a period has only one medicine, it's a simple yes/no.
- **Touch or voice** — every confirmation can be a large-button tap **or** a spoken *"I took them."* The alarm reads the reminder aloud and listens hands-free.
- **Family awareness** — a linked caregiver can confirm doses remotely and is alerted after a configurable delay (default 30 min) if a dose isn't confirmed.
- **Adherence & sharing** — a dashboard shows taking rate, on-time rate, a daily heat calendar, and per-medication breakdown. The patient can generate a PDF + FHIR Bundle report and authorize sharing it with a chosen physician.

---

## The four design pillars

| Pillar | What's implemented |
|---|---|
| **1. Two-way confirmation** | Asks **"Did you take all of them?"** per time period — **Yes** confirms all; **No** lets the patient or family pick which were missed (by tap or voice); plus **Later**. Re-prompts and escalates if there's no response. Records who confirmed, when, and how (touch vs voice). |
| **2. Caregiver connectivity** | Patient/Family mode switch; caregiver can confirm remotely; missed-dose alert banner; configurable escalation delay (15/30/45/60 min); shared adherence view. |
| **3. Personalized, adaptive reminders** | Detects when a period is consistently taken late and offers to move the reminder; per-period context tips ("Best taken with breakfast"); urgency-aware tone for overdue doses. |
| **4. Multi-modal interaction** | Visual (large type, color cues), audio (spoken reminders + spoken alarm), and haptic (device vibration on the alarm). |

---

## Deliverables in this project

| File | Purpose |
|---|---|
| `index.html` | **The app.** Self-contained — all UI, styles, and logic in one file. (Also delivered standalone as `pill_reminderz_app.html`.) |
| `manifest.json` | Web app manifest — name, icons, standalone display. |
| `sw.js` | Service worker — lets the installed app open offline. |
| `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png` | App icons (capsule mark). |
| `README.txt` | Plain-text deploy/install steps that travel inside the bundle. |
| `pill-reminderz.zip` | The above packaged for one-drag Netlify deploy. |
| `pill_reminderz_plan.html` | The full implementation plan (architecture, data flow, SMART auth, mockups, code snippets). |

---

## Run, deploy & install

### Quick desktop look
Open `index.html` in a browser. Everything renders, but on `file://` the browser blocks the **microphone** and **notifications**, so voice and alarm permissions won't behave like the real thing.

### Deploy to a real HTTPS URL (Netlify, free, no account)
1. Keep all bundle files together in a folder named `pill-reminderz`.
2. Open **https://app.netlify.com/drop**
3. Drag the **`pill-reminderz` folder** onto the drop zone (the folder itself — not loose files, not the `.zip`).
4. Netlify returns a live link like `https://your-name.netlify.app`.
5. *(Optional)* Claim the site (free sign-up) to rename it and redeploy later.

> **Why HTTPS is required:** microphone/speech, notifications, the service worker, and "Add to Home Screen" only work in a **secure context** — an `https://` URL or `localhost`. A plain `http://` LAN address (e.g. `192.168.x.x`) will not enable them.

### Install on iPhone 17 / iOS
1. Open the HTTPS link in **Safari** (required for install).
2. **Share → Add to Home Screen → Add.**
3. Launch from the new icon — it runs full-screen, respects the safe areas (Dynamic Island / home indicator), and works offline.
4. Allow **Microphone** and **Notifications** on first run.

The frame is sized to the iPhone 17 logical viewport (**402 × 874 pt**, DPR 3, 6.3″ display) and goes edge-to-edge on the device while showing a phone frame on desktop for review.

### After redeploying a new version
Fully close the Home-Screen app and reopen it so the service worker loads the update. The cache is versioned and self-clears.

---

## How it works (architecture)

**Front end only, today.** A thin single-file client holds the UI, an in-memory/`localStorage` state object, and a simple `render()` loop. There is no real backend in the prototype.

### Core data model
- **Medications** carry an RxNorm code, a frequency code (QD/BID/TID/QID/QHS), and UMS-derived times.
- **Dose events** are generated per medication per scheduled time, per day.
- **The adherence log** is keyed `date|medId|time → { status, loggedAt, by, channel }` where `status` ∈ taken/skipped/missed, `by` ∈ patient/caregiver, `channel` ∈ touch/voice.
- **Period grouping** maps each dose's time to its UMS period so verification, alarms, and voice all operate on a whole period.

### Frequency → UMS mapping
| Frequency | Times |
|---|---|
| QD / daily | morning |
| BID | morning + evening |
| TID | morning + noon + evening |
| QID | morning + noon + evening + bedtime |
| QHS | bedtime |

Default anchors (editable in Settings): **morning 08:00, noon 12:00, evening 18:00, bedtime 22:00** — within the IOM/UMS windows (morning 6–8 AM, noon 11 AM–1 PM, evening 4–6 PM, bedtime 9–11 PM).

### Sharing
A `taken` event maps to a FHIR `MedicationAdministration` (`status = completed`); skipped/missed map to `not-done` with a `statusReason`. The report is a `Bundle` plus a human-readable summary, released only on patient authorization.

---

## Clinical & health-literacy basis

- **Universal Medication Schedule (UMS):** proposed in the IOM's 2008 report *Standardizing Medication Labels*, the UMS expresses dosing using four standard intervals (morning, noon, evening, bedtime) instead of vague "twice daily" language. It exists because patients were markedly more likely to correctly interpret UMS instructions than standard labels, with the biggest gains among lower-literacy adults and those on five or more medications.
- **Plain language throughout:** the UI uses simple words ("medicines," "I took them all," "Take all 3 medicines now"), numerals instead of spelled-out numbers, short sentences, large tap targets, and color/voice cues — aimed at the substantial share of U.S. adults with limited health literacy and at older users.
- **Safety guardrails:** PRN medications are never given a fixed alarm; high-risk classes (e.g. anticoagulants) are flagged for extra care; confirmations are labeled honestly as **self-report**, not directly-observed therapy.

---

## Privacy, HIPAA & disclaimers

The app includes a first-use **consent gate** and a **Privacy & legal** section (Settings) with a Privacy Notice, Medical Disclaimer, and Terms of Use, plus a patient **authorization** step before any report is shared.

Key points reflected in that language:
- Data stays under the patient's control; nothing is sold or used for advertising.
- Safeguards are described as **aligned with the HIPAA Security Rule** (encryption in transit/at rest, access controls, audit logging).
- **HIPAA applicability depends on deployment:** when offered by/with a covered entity, the developer acts as a Business Associate under a BAA; as a direct-to-consumer app it is generally governed by the FTC Act, the FTC Health Breach Notification Rule, and state privacy laws — with HIPAA-aligned safeguards applied regardless.
- Caregiver sharing and provider sharing are patient-initiated and revocable.

> ⚠️ **The in-app legal text is template language for demonstration and must be reviewed by qualified privacy/health-law counsel before any real-world use.** This README is not legal advice.

---

## Known limitations (it's a prototype)

- **"Connect to your provider" is simulated** — it does not contact a real EHR. The medication list is sample data.
- **Data is local to the device** (`localStorage`); there is no server, account, or sync.
- **Reminders fire only while the app is open/active.** Reliable background alarms require a native build.
- **Voice** uses the browser Web Speech API. It works in desktop Chrome/Edge and in **Safari on iPhone when the site is open in the browser** — but Apple **blocks speech recognition inside an installed (Home-Screen) PWA**, so in-app voice does not run on iPhone. The app detects this and hides the mic there; touch verification always works. Reliable in-app iPhone voice requires the native (Capacitor) build. Firefox doesn't support recognition.
- **Notifications & mic** require an HTTPS deployment and user permission.

---

## Path to production

1. **Real data:** point "Connect" at the SMART Health IT sandbox (then Epic/Oracle sandboxes) to pull a real test patient via OAuth2 + PKCE; read `MedicationRequest` / `MedicationStatement`; normalize on RxNorm.
2. **Backend:** stand up the adherence ledger, token/refresh store, caregiver linking (`RelatedPerson` + `Consent`), the push scheduler, and report/Bundle export.
3. **Reliable alarms & native features:** wrap this same front end in **Capacitor** for native local notifications, on-device speech recognition, and haptics; distribute via TestFlight.
4. **Sharing:** secure expiring links + portal upload + FHIR `DocumentReference`, with optional EHR write-back where supported.
5. **Compliance:** privacy/health-law review of the deployment model; security review; FTC Health Breach Notification readiness or a BAA, as applicable.

See `pill_reminderz_plan.html` for the detailed architecture, data-flow diagrams, SMART auth sequence, mockups, and code snippets.

---

## Changelog

- **v0.19 — Beyond reminders (intentional non-adherence):** four evidence-aligned additions. (1) **Reason-for-not-taking capture** — after a dose is marked not taken, a blame-free picker asks why (side effects, don't need it, felt fine, cost, ran out, forgot), stored with the entry for the report/care team. (2) **Right-moment education** — belief-driven reasons surface a plain-language "why this matters" for that medicine, with a "share my reason with the care team" action; education is also available anytime via "ⓘ Why this matters" on the Meds screen. (3) **Real medication photos** — caregivers can add/replace a photo of each pill (stored on-device), shown in place of the drawn graphic everywhere. (4) **Patient-simple / caregiver-rich split** — the patient sees just Today + Meds; Adherence and Share appear in Family mode, keeping the everyday surface simple.

- **v0.18 — Cleaner completed cards:** once a period is confirmed taken or not, its medicines show as a compact name-only list (pill + name + status), hiding the prescription sig and "take with food / don't crush" notes. Due and upcoming periods still show full instructions where they're needed.

- **v0.17 — Time-of-day headers:** upcoming doses are now labeled by when they're due — "To take this morning / this afternoon / this evening / at bedtime" — instead of a generic "To take next," while due doses stay under "To take now."

- **v0.16 — Now vs Next:** the Today screen now separates doses that are **due ("To take now")** from later-in-the-day doses (**"To take next"**). Once the current period is taken or missed, remaining periods move under "To take next" instead of all reading "To take now," and the greeting stays personalized ("Good afternoon, Robert"). Also fixed the reminder screen so pills line up in a straight column instead of appearing staggered.

- **v0.15 — SMART sandbox upgrades:** the real SMART on FHIR launch (OAuth 2.0 + PKCE against the SMART Health IT sandbox) now also pulls **MedicationStatement** alongside MedicationRequest (deduped), reads the **patient's name** from the Patient resource into the greeting, and derives dose **frequency from FHIR timing** (plus strength parsing). Added a **Settings → Testing tools → "Go to Connect screen"** button so the sandbox launch is easy to reach. Synthetic test patients only — no real PHI.

- **v0.15 — Real SMART on FHIR sandbox connection:** the Connect screen now offers a genuine OAuth 2.0 + PKCE standalone patient launch against the public **SMART Health IT sandbox** (synthetic patients, no real PHI). It exchanges the auth code for a scoped token, fetches the patient's **MedicationRequest** resources, maps them into the reconcile list (name, RxNorm, sig, guessed schedule, food/crush guardrails), and continues into the app. Access token is kept in sessionStorage for the session only. The simulated demo path remains for offline testing. *Production (Epic/Emory) still requires app registration, backend token handling, Keychain storage, and privacy/security review.*

- **v0.14 — Face ID first:** when biometric unlock is enabled, the lock screen now opens straight into a Face ID / fingerprint prompt and only falls back to the PIN pad if it fails, is cancelled, or isn't available (with an "Enter PIN instead" option always present). Still a demo stand-in; biometrics need HTTPS and are most reliable in the Safari tab / a native build.

- **v0.13 — Demo app lock:** optional PIN gate on open (Settings → App lock), with an optional Face ID / fingerprint unlock via WebAuthn that falls back to PIN. Clearly labeled a demo stand-in — real patient-data protection requires SMART on FHIR authentication and Emory privacy/security review; the PIN is stored on-device and is not real security.

- **v0.12 — Honest adherence accounting:** the dashboard and shared report now split missed doses into **"Not taken" (confirmed)** vs **"No response" (never logged)**, with a three-segment overall bar and per-medicine detail. Un-logged past doses already counted against adherence (denominator = all scheduled past doses); now the report shows *why* a number is low instead of lumping skipped and unconfirmed together. Compacted the Today header (smaller progress ring, removed duplicate count) so the next dose sits higher on first screen.

- **v0.11 — Correct a logged dose:** completed period cards now have a **"✏️ Change this"** button that reopens the per-medicine picker pre-filled with what was recorded, so a mistaken Taken/Not-taken can be fixed. Scoped to **the same day**; either patient or family can correct, and the corrected entry keeps who/when/how attribution for the report.

- **v0.10 — No-response follow-up:** if a dose isn't confirmed, the app now automatically **re-reminds the patient** (configurable: after 10/15/20/30 min, Once / Twice / Until answered) with a "🔁 Follow-up reminder" before family is alerted at the escalation time. Settings → Reminders & follow-up. *Works while the app is open; reliable closed-app delivery needs the native build.*

- **v0.9 — Safety & adherence UX:** **visual pill identification** (a representative shape + colour graphic for each medicine) on the Today cards, the alarm, the picker, and the med list; **contextual guardrails** ("Take with food," "Swallow whole — do not crush," "Do not stop without asking your doctor") shown directly on the alarm and cards; **zero-scroll Today** (the dose to take now sits at the top, progress ring below) with a 16px text floor and ≥48px tap targets; and **streak tracking** — a "🔥 N-day streak" banner celebrating consecutive days of perfect adherence. *Note: pill graphics are representative (shape/colour), not photographs — real RxImage photos or a caregiver-uploaded photo are the production upgrade.*
- **v0.8 — Caregiver-aware dialogue:** in Family mode, every spoken and on-screen prompt addresses the caregiver and refers to the patient by name and pronoun (e.g. *"Did Robert take all his morning medicines?"*), including the high-risk read-back, picker title, and confirmation. Added a patient pronoun setting (he/she/they). Patient self-report mode unchanged.
- **v0.7 — Elderly-focused UX:** larger text & tap targets with an in-app "Larger text" toggle; warm confirmation with **Undo** after logging; explicit **Took / Didn't** buttons per medicine in the picker (no ambiguous toggle); **"Read it again"** on the alarm; spoken **read-back confirmation for high-risk meds** before a voice "yes" is recorded; clearer "tap a button or say yes/no" guidance; blame-free wording (no "skipped/missed/failed" in patient view); higher-contrast secondary text; and developer buttons (Test reminder / voice) moved out of the patient screen into Settings.
- **v0.6 — Confirmation question + voice hardening:** verification now asks *"Did you take all your medicines?"* with a tap-or-voice picker for choosing which were missed; voice flow now detects the iOS installed-PWA restriction and degrades gracefully (hides mic, points users to Safari, keeps touch); bumped the service-worker cache so deploys refresh cleanly.
- **v0.5 — Installable PWA + iPhone 17:** added web manifest, offline service worker, app icons, and Netlify/Home-Screen packaging; sized the device frame to the iPhone 17 viewport with safe-area handling; fixed reconcile-screen scrolling; added a demo-data toggle (seeded history ↔ empty day) and a clean-reset path.
- **v0.4 — UMS scheduling + period verification + compliance:** moved scheduling onto the Universal Medication Schedule; switched verification to per-time-period batch confirmation; added adaptive timing, caregiver escalation, multi-modal (audio/haptic) cues, and plain health-literate language; added the consent gate, Privacy Notice, disclaimers, and share authorization.
- **v0.3 — Voice verification:** spoken alarm prompt + hands-free speech confirmation for patient and caregiver, with touch unchanged.
- **v0.2 — Working prototype:** end-to-end clickable app (connect → reconcile → today → alarm → caregiver → adherence → share) with sample FHIR data.
- **v0.1 — Implementation plan:** architecture, data flow, SMART auth, mockups, and code snippets (`pill_reminderz_plan.html`).

---

*Pill Reminderz is a working-title prototype. Clear the name for trademark before building out the brand. Not medical advice — in an emergency call 911.*
