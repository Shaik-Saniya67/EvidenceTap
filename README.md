# EvidenceTap

One tap captures audio, time and location into a record that shows if anything is changed afterwards.

🏆 **Winner, Safety & Accessibility Award**, InnovateHER Hackathon 2026 (Girls Who Code)

> Project history: EvidenceTap was first built for HERHACK 2026 (Student Innovation track). For InnovateHER it has been revised and re-documented; see "What changed for InnovateHER" below.

- Live demo: https://evidencetap.onrender.com/
- Demo video: https://www.youtube.com/shorts/rXUbogUpy7U
- Source code: https://github.com/Shaik-Saniya67/EvidenceTap

### Trying the live demo

- The demo runs on Render's free tier. It may take up to a minute to wake after inactivity, and records are **temporary** (the site shows a warning). Download the PDF and audio of anything you want to keep.
- Recording and location need a phone browser over HTTPS and your permission. Use Android Chrome for best audio playback.
- Please use test data only. Do not record real incidents on the demo server.

---

## The problem

Harassment often happens in seconds. When a woman later goes to report it, she frequently has nothing she can show: no recording, or a recording nobody can confirm is unedited, with no reliable time or place attached. Complaints can stall at that step.

## Why it matters

Reporting depends on evidence that someone else can check. Without it, a report can come down to one person's word against another's, which discourages women from reporting at all. EvidenceTap does not try to prevent harm. It targets one specific gap: having evidence in a form that can be verified.

## What it does

- **Capture.** One tap starts a visible audio recording and notes the time and GPS. Audio uploads in 5-second parts while recording, so earlier parts survive if the phone is lost.
- **Evidence chain.** Every file is SHA-256 hashed and linked to the one before it (hash chain with server timestamps). Editing or reordering anything breaks the chain.
- **Add context.** Photos or screenshots, plus an incident form. Each save is a new timestamped version; nothing is overwritten.
- **Share.** A private link for a trusted contact, with two scopes: location only, or location and evidence. The contact sees a live position while recording and can mark "responding", "calling" or "informed authorities".
- **Complaint-ready PDF.** Summary, every file's fingerprint, and a QR code that opens the verify page.
- **Verify.** Anyone can drop a file on `/verify`. Its fingerprint is computed in the browser (the file is not uploaded) and checked against the records.
- **Control.** The owner can delete a record and all its files at any time. Helplines 112 and 181 are one tap away.
- **Exit Call (simulated).** An optional on-screen incoming-call interface (Accept/Decline, elapsed time, Mute/Speaker toggles). It is a visual interaction only: it does not place a real call, play audio or record anything.

## What changed for InnovateHER

- Re-documented the project against InnovateHER's questions and the Safety & Accessibility track.
- Added the simulated Exit Call screen.
- Expanded the audio-reliability handling and tests (see below).

## How it works

1. The owner taps record on the capture page. The browser records audio in 5-second parts and uploads each with a sequence number.
2. The server hashes each part and links it to the previous one. On stop, the server seals the recording, checks for gaps, re-hashes every part and builds the audio in sequence order.
3. A trusted contact can follow a private share link for live location and respond with a status.
4. The owner generates a PDF with all fingerprints and a QR code. Anyone can later check a file on the verify page: "Match" or "No match".

### How audio recording stays reliable

- **Idempotent uploads.** Re-sending the same bytes for a part number adds nothing (and repairs the stored file if it was damaged). Different bytes for an already-saved number are refused with HTTP 409 and the original is never replaced.
- **Safe sealing.** Sealing runs in one database write transaction, so it cannot race with uploads or another seal request, and repeating it is harmless.
- **Nothing sealed silently incomplete.** If parts are missing or damaged, sealing is refused (HTTP 409) and the message names the part numbers. The recording can be completed later, or explicitly sealed as incomplete; the record then says so.
- **Retry and recovery in the browser.** Temporary failures are retried with a growing delay. A part that still fails is kept, never discarded, and the user chooses to retry or seal as incomplete.
- **Limit.** Parts not yet uploaded live in the browser tab only; closing the tab loses them.

## Technologies used

FastAPI, SQLite, vanilla HTML/JS (MediaRecorder, Geolocation, SubtleCrypto), reportlab and qrcode for the PDF. There is no machine-learning model; the logic is deliberately rule-based and easy to audit.

## Acknowledgements

- Open-source libraries: FastAPI, Uvicorn, reportlab, qrcode.
- AI assistance: `Claude and ChartGPT were used for code help, debugging and writing support`

## Challenges

- Making recording survive unreliable networks and lost phones, which led to chunked uploads, idempotent retries and safe sealing.
- Keeping the verification honest: showing whether a file changed without overstating what that proves.
- Browser limits on microphone and location (HTTPS required on phones; Safari/iOS audio format differences).

## What I would improve next

- Trusted third-party timestamps (RFC 3161) instead of the server clock alone.
- End-to-end encryption for stored files, and redaction tools.
- Persistent offline queue so parts survive a closed tab.
- A native app, to allow hardware-button triggers and recording with the screen locked.

## Honest limits

- It is a web page, not a native app. It cannot record with the phone locked, be triggered by hardware buttons, or hide the browser's microphone indicator, and it deliberately does not try to. Recording is always visible and user-started.
- Audio parts are joined by simple concatenation. This works for Chrome and Android (WebM). Safari/iOS MP4 output may not play back as one file.
- Server timestamps come from the server clock. The phone's clock difference is recorded and flagged.
- Files are stored unencrypted on the server.
- The tool helps organise evidence and shows whether files changed. It does not guarantee a recording is admissible in court; the PDF says so.
- Prototype scale: one SQLite file, no accounts. Owner access is a secret token in the browser's local storage; clearing browser data loses access to the record.

## Run it

```
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

Open http://localhost:8000. Microphone and location need HTTPS on a phone, so for real-device testing deploy it (Render, Railway, Fly) or use an HTTPS tunnel. `localhost` works on the same machine.

Optional environment variables:

| Variable | Purpose |
|---|---|
| `TELEGRAM_BOT_TOKEN` | Sends the share link to a Telegram chat ID. WhatsApp link sharing works without it. |
| `EVIDENCETAP_DATA` | Folder for the database and files (default `./data`). |
| `EVIDENCETAP_DEMO=1` | Enables `/api/demo/tamper/{id}`, which flips one byte in a stored file to show the integrity check failing. Never enable in real use. |
| `EVIDENCETAP_TEMP_STORAGE` | Defaults to on: every page shows a "demo server, records are temporary" warning. Set to `0` only when `EVIDENCETAP_DATA` points at a persistent disk. |

Storage is temporary on Render's free tier: local files, including SQLite databases, are lost on redeploy, restart and spin-down. Use it for demos only.

## Tests

```
python test_flow.py                              # 40 checks: capture, chain, sharing scopes, PDF, verify, tamper detection, delete
python -m unittest -v test_audio_reliability     # 25 checks: duplicate/conflicting/missing/out-of-order chunks, finish races, corruption
node test_uploader.js                            # 9 checks: upload retry and recovery logic
```

The same three commands run in GitHub Actions (`.github/workflows/tests.yml`).

## Demo script (about 2 minutes)

1. Phone A: tap, speak for 10 seconds. Phone B (trusted contact) opens the share link and shows the position and a "Recording right now" badge.
2. Contact taps "I'm responding"; Phone A shows it.
3. Stop and seal. Add a photo and a note. Open the PDF.
4. Scan the PDF's QR code: the verify page shows INTACT.
5. Edit or re-save the audio and drop it on the verify page: "No match". Drop the original: "Match".
6. With demo mode on, call the tamper endpoint and re-check: "file content changed".

## Files

```
app.py                     API, hash chain, PDF, verify
static/                    index (capture), record (owner view), share (trusted contact), verify
static/uploader.js         chunk upload queue: retry, backoff, keep-on-failure
test_flow.py               end-to-end checks
test_audio_reliability.py  audio reliability regression tests
test_uploader.js           tests for the upload queue
```
