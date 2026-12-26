# Conclusions

Status: **proposed**, for Nir to confirm or change, except decision 5 below, which Nir confirmed on 2026-12-26. Date: 2026-12-26.

These rest on this reading of "processing could be done offline": **processing is deferred** (it runs after the recording, possibly using the network), and a fully no-connection mode is a later option. If the stricter reading is required from day one, see [What changes if offline means no connection](#what-changes-if-offline-means-no-connection).

## Decisions

### 1. Audio is the source of truth, saved safely and immediately
Record in short segments straight to disk, keep the original audio, and never block recording on anything else. Every transcript, extracted item and summary links to audio timestamps. This also means transcription and processing can be redone with better models later.

### 2. Transcription is deferred and sits behind one `Transcriber` interface
Each result records which engine and model produced it, so engines can change without touching the rest of the app.

### 3. Transcription engine: on-device by default, cloud as an opt-in upgrade
- **iOS 26 and later:** Apple's `SpeechAnalyzer`. Free, private, fast, no duration cap.
- **Android, and iOS before 26:** a Whisper-family model on the device (small-class), with voice-activity detection ahead of it.
- **Cloud batch transcription:** off by default, available for users who want higher accuracy on hard audio, using a vendor with no-training and short-retention terms. At today's listed prices a heavy user costs roughly $0.60 to $5 a month, so it is affordable if we pay for it.
- Why on-device first: rants are emotional and the product promise is context you own. The accuracy risk is real but is checked by the evaluation below, and because audio is kept, upgrading later is free.

### 4. Processing is a staged, re-runnable pipeline
Ingest, clean, classify (four types), extract per type, merge into the directory, then periodic synthesis. Raw inputs are never overwritten, and each stage records its model and prompt version. See [content-processing.md](content-processing.md).

### 5. Processing models: hybrid, with the cloud doing merge and synthesis
**Confirmed by Nir (2026-12-26):** transcripts may go to a cloud model with consent. Ship with cloud processing and add a private, on-device-only mode later on the same pipeline when it is good enough.

- On-device for cheap private steps: classification, titling, name redaction.
- A strong cloud model for extraction, merge and synthesis, because small on-device models are weak at keeping a directory consistent over months and at writing a good reflection, and the on-device context windows are small.
- This needs an honest privacy line in the product: transcripts are sent to a model provider for processing, with consent, minimal content, and no-training terms. The "context you own" claim is about where the directory lives and that it is exportable, not about nothing ever leaving the phone. This is the decision most worth Nir's attention, because it shapes the pitch.
- A bring-your-own-key option is cheap to add and fits the GPL-3.0 licence.

### 6. Storage: SQLite plus generated, editable Markdown
SQLite holds immutable inputs, results and indexes. Markdown files are the portable, user-editable view, with the pipeline writing only machine-owned sections. See [content-processing.md](content-processing.md#option-3-database-plus-markdown-view-recommended).

### 7. Scheduling: process soon after recording when online, catch up later
Opportunistic background work (charging or Wi-Fi), plus catch-up on app open. Do not promise a result within minutes on iOS. Show per-recording status.

## What these decisions rest on

- Mobile is the primary product, and capture needs to be one gesture.
- Recording and processing are separated in time on purpose. This is the product's differentiator, so there is no live feedback while recording.
- Processing quality on the directory (merge and synthesis) matters more than raw transcription accuracy, since an LLM can repair small transcription errors from context but cannot recover a topic that was merged wrongly.

## What changes if offline means no connection

- Transcription is unchanged (on-device already).
- Processing would use on-device models only: classification and per-recording summaries are feasible, merge and synthesis would be noticeably weaker and would need chunking to fit small context windows. Device support would be limited to recent phones.
- It would work as a "private mode" built on the same pipeline, since stages and storage do not change, only the model behind each stage.

## Risks and unverified items

| Risk | Why it matters | How to settle it |
|---|---|---|
| Lock-screen and background recording on iOS | The fastest capture path is the one developers report failing (audio session activation errors, Live Activity start errors) | Prototype the Action Button and Lock Screen control on real devices before building anything else |
| Android microphone foreground service from a Quick Settings tile | New background-start limits on recent Android versions (unverified) | Prototype on Android 14 and later on two vendors |
| On-device accuracy on real rants | Public benchmarks use clean read speech | The evaluation below |
| Whisper hallucinations on long silences | Rants have pauses | Voice-activity detection plus checks in the evaluation |
| Apple on-device model context size on current devices | Determines how much chunking the on-device steps need | Read `contextSize` on a test device |
| Cloud pricing and terms | Prices above come from an aggregator and move often | Check vendor pages and data-retention terms when choosing a vendor |
| Languages | Not yet decided. Apple covers about 30 locales and Whisper 100+ | Decide supported languages for the first release |

## Open questions for Nir

1. ~~Where may transcripts go for processing?~~ Answered: cloud with consent, on-device mode later.
2. **Which platforms first?** iOS first lets us use Apple's engine and App Intents and keeps the first build simple. Both at once means a Whisper-family model, and probably a cross-platform framework.
3. **Which languages at launch?**
4. **Do we want an account and sync in the first version,** or a single device with export? This decides whether Markdown lives in iCloud Drive or on a server.

## Next step: a small evaluation before building

1. Collect or record 10 to 15 sample rants of 1 to 30 minutes in realistic conditions (walking, car, kitchen, quiet room), including some in the user's other languages.
2. Run each through Apple `SpeechAnalyzer`, a small and a medium Whisper-family model, and one or two cloud APIs. Compare error rate on a hand-corrected sample, behaviour in silences, and time and battery on a mid-range phone.
3. Run the same transcripts through the extract and merge steps on a cloud model and on an on-device model. Judge whether the resulting directory entries are correct and useful after five or six recordings.
4. Prototype one-gesture capture on iOS and Android.

The results settle decisions 3 and 5 with data and not guesses.
