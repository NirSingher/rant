# Conclusions

Status: proposed, except where marked confirmed · Updated: 2026-12-27

The numbered decisions are logged with IDs in [decisions.md](decisions.md). The platform and scope are in [architecture.md](architecture.md).

**Confirmed by Nir:** iOS 26 is acceptable as the minimum, audio is kept on the phone and never in the cloud (2026-12-27; transcripts, tags, summaries and conclusions are kept too), rants are classified automatically first with accuracy evaluated before deciding on user tags, iPhone first, English only, cloud processing with consent and an on-device mode later, a login gate in the first version, and accounts and sync built into the architecture but implemented later.

These rest on this reading of "processing could be done offline": **processing is deferred** (it runs after the recording, possibly using the network), and a fully no-connection mode is a later option. If the stricter reading is required from day one, see [What changes if offline means no connection](#what-changes-if-offline-means-no-connection).

## Decisions

### 1. Audio stays on the phone for 24 hours, never in our cloud; transcripts and artifacts are kept
**Updated 2026-12-27 after Nir's decision.** History: on 2026-12-26 Nir said the recording should not be kept ([E-012](decisions.md)). On 2026-12-27 he changed it: keep the audio on the local device for now, but not in the cloud ([E-014](decisions.md)). Transcripts, tags, summaries, conclusions and other processed artifacts are kept as before. The original proposal to keep audio as the source of truth ([E-001](decisions.md)) was superseded in between.

**Nir added on 2026-12-27:** a daily sweep removes recordings more than 24 hours old from the phone ([E-015](decisions.md)). So the audio is a short-lived working copy, and the transcript is again the lasting source of truth.

Record in short segments straight to disk and never block recording on anything else. Keep the audio on the device only, for up to 24 hours.

What this means:
- Audio is never uploaded to, synced through or stored on our servers. Nir confirmed that the user's own iCloud device backup carrying it is fine: that is the user's cloud, not ours. So audio is not excluded from device backup, and it can survive a lost phone.
- A transcript can be redone with a better engine only within the 24-hour window. After the sweep it cannot, so the first transcription has to be good. Processing (extract, merge, synthesise) can always be re-run from the transcript. Store per-segment confidence and let the user correct text.
- A recording over 24 hours old with no saved transcript is not covered by Nir's instruction. Nir confirmed ([E-016](decisions.md)): the sweep only removes audio whose transcript is saved and complete, and keeps the rest, retries, and warns the user.
- Extracted items link to transcript spans, and to audio moments where useful.
- Storage stays small, since at most about a day of audio is on the phone. A heavy user at 30 minutes a day holds under 10 MB. The user can still delete a recording early. Keep audio storage and the sweep behind one component, in case the retention rule changes.
- The sweep cannot be guaranteed daily on iOS, because background time is granted by the system. Run it at app launch and in an opportunistic background task, so recordings are removed "at least" 24 hours after they were made, and usually soon after.
- Cloud transcription cannot be offered while this holds, because it sends audio to a vendor. Transcripts still go to the cloud model for processing, which Nir confirmed ([E-006](decisions.md)).

### 2. Transcription is deferred and sits behind one `Transcriber` interface
Each result records which engine and model produced it, so engines can change without touching the rest of the app.

### 3. Transcription engine: on-device by default, cloud as an opt-in upgrade
- **First version (iPhone, English):** Apple's `SpeechAnalyzer`, which needs iOS 26 or later. Free, private, fast, no duration cap.
- **Later:** a Whisper-family model on the device (English-only weights are smaller and more accurate for English) as a fallback for older iPhones, and the main engine on Android, with voice-activity detection ahead of it.
- **Cloud batch transcription:** not offered while audio must stay off the cloud ([E-014](decisions.md)). If that changes, it would be off by default, with a vendor on no-training and short-retention terms. At today's listed prices a heavy user costs roughly $0.60 to $5 a month.
- Why on-device first: rants are emotional and the product promise is context you own. The accuracy risk is real but is checked by the evaluation below, and because audio is deleted after 24 hours, re-transcribing with a better engine is possible only within that window.

### 4. Processing is a staged, re-runnable pipeline
Ingest, clean, classify (four types, detected automatically, see [E-013](decisions.md)), extract per type, merge into the directory. Synthesis (conclusions, action items, digests) comes later, as a workflow over stored artifacts, not in the first version ([E-017](decisions.md)). Raw inputs are never overwritten, and each stage records its model and prompt version. See [content-processing.md](content-processing.md).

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
| Android microphone foreground service from a Quick Settings tile (later phase) | New background-start limits on recent Android versions (unverified) | Prototype when Android is planned |
| On-device accuracy on real rants | Public benchmarks use clean read speech | The evaluation below |
| Whisper hallucinations on long silences | Rants have pauses | Voice-activity detection plus checks in the evaluation |
| Audio is lost with the phone, or not yet transcribed | Audio is local only on our side and swept after 24 hours ([E-014](decisions.md), [E-015](decisions.md)) | Transcripts are kept and later synced, so the directory survives. Only the last day of audio is at risk. iCloud device backup may hold it, but is not relied on |
| A bad transcript cannot be redone after 24 hours | The sweep removes the audio ([E-015](decisions.md)) | Coverage check, confidence scores, user correction, and an engine chosen by the evaluation |
| Recording not transcribed within 24 hours | Nir's rule does not say what to do | Keep it until transcribed, retry, and warn the user (confirmed, [E-016](decisions.md)) |
| Automatic classification may be wrong | Wrong type means the wrong extraction prompt | The classification evaluation below decides whether users must tag |
| Apple on-device model context size on current devices | Determines how much chunking the on-device steps need | Read `contextSize` on a test device |
| Cloud pricing and terms | Prices above come from an aggregator and move often | Check vendor pages and data-retention terms when choosing a vendor |

## Open questions for Nir

1. ~~Where may transcripts go for processing?~~ Answered: cloud with consent, on-device mode later.
2. ~~Which platforms first?~~ Answered: iPhone first.
3. ~~Which languages at launch?~~ Answered: English only.
4. ~~Account and sync in the first version?~~ Answered: a login gate now, sync designed in and built later. See [architecture.md](architecture.md).
5. ~~Is iOS 26 as the minimum acceptable?~~ Answered: yes.
6. ~~Is iCloud device backup of the audio acceptable?~~ Answered: yes, it is the user's cloud. Never our cloud.
7. ~~What happens to a recording more than 24 hours old with no saved transcript?~~ Answered: keep it until transcribed, retry, and warn the user.

## Next step: a small evaluation before building

1. Collect or record 10 to 15 sample rants of 1 to 30 minutes in realistic conditions (walking, car, kitchen, quiet room), in English.
2. Run each through Apple `SpeechAnalyzer`, a small and a medium Whisper-family model, and one or two cloud APIs. Compare error rate on a hand-corrected sample, behaviour in silences, and time and battery on a mid-range phone.
3. Classify each sample automatically and compare with a hand label. Judge whether wrong or mixed cases are rare enough to rely on, or whether users should tag their own rants.
4. Run the same transcripts through the extract and merge steps on a cloud model and on an on-device model. Judge whether the resulting directory entries are correct and useful after five or six recordings.
5. Prototype one-gesture capture on iPhone (Action Button and Lock Screen).

The results settle decisions 3 and 5, and whether classification needs user tags, with data and not guesses.
