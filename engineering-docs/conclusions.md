# Conclusions

Status: proposed, except where marked confirmed · Updated: 2026-12-27

The numbered decisions are logged with IDs in [decisions.md](decisions.md). The platform and scope are in [architecture.md](architecture.md).

**Confirmed by Nir:** iOS 26 is acceptable as the minimum; audio stays on the phone and is never stored on our cloud, but it is uploaded for transcription and not kept by rant (2026-12-28, [E-019](decisions.md)); transcripts, tags, summaries and conclusions are kept; rants are classified automatically first with accuracy evaluated before deciding on user tags; iPhone first; English only; cloud processing with consent and an on-device mode later; a login gate in the first version; and accounts and sync built into the architecture but implemented later.

These rest on Nir's meaning of "offline", settled on 2026-12-27 ([E-018](decisions.md)): **not in real time**. Recording works with no connection and is queued. Transcription and processing both assume a connection and run when the phone is online. A fully on-device mode with no connection is a later option, described in [On-device-only mode (later)](#on-device-only-mode-later).

## Decisions

### 1. Audio stays on the phone, is never stored on our cloud, and is swept after 24 hours; transcripts and artifacts are kept
**Updated 2026-12-27 after Nir's decision.** History: on 2026-12-26 Nir said the recording should not be kept ([E-012](decisions.md)). On 2026-12-27 he changed it: keep the audio on the local device for now, but not in the cloud ([E-014](decisions.md)). Transcripts, tags, summaries, conclusions and other processed artifacts are kept as before. The original proposal to keep audio as the source of truth ([E-001](decisions.md)) was superseded in between.

**Nir added on 2026-12-28 ([E-019](decisions.md)):** when a queued rant uploads, the audio is sent to a transcription vendor and is not stored by rant. So "never in our cloud" now means never stored on or synced through our servers. The audio does leave the phone for the transcription call.

**Nir added on 2026-12-27:** a daily sweep removes recordings more than 24 hours old from the phone ([E-015](decisions.md)). **Corrected on 2026-12-28 ([E-022](decisions.md)):** audio is kept until processing is done, not only until it is transcribed, so the analysis can go back to the original recording when something does not make sense. So the sweep removes a recording only when it is more than 24 hours old and its processing is done. The audio is a working copy that lasts through processing, and the transcript is the lasting source of truth.

Record in short segments straight to disk and never block recording on anything else. Keep the audio on the device until processing is done and at least until the sweep.

What this means:
- Audio is never stored on or synced through our servers, and is uploaded only to a transcription vendor for the transcription call. Nir confirmed that the user's own iCloud device backup carrying it is fine: that is the user's cloud, not ours. So audio is not excluded from device backup, and it can survive a lost phone.
- While the audio exists, a transcript, or a doubtful span of it, can be redone, and the analysis can go back to the original ([E-022](decisions.md)). After the sweep it cannot, so the first transcription still has to be good. Processing (extract, merge, synthesise) can always be re-run from the transcript. Store per-segment confidence and let the user correct text.
- A recording that is not processed within 24 hours, or whose processing keeps failing, is kept: the sweep only removes audio whose processing is done ([E-016](decisions.md), amended by [E-022](decisions.md)). The app retries and warns the user, and the user can discard the audio by hand ([E-024](decisions.md)).
- Extracted items link to transcript spans, and to audio moments where useful.
- Storage stays small, since at most about a day of audio is on the phone. A heavy user at 30 minutes a day holds under 10 MB. The user can still delete a recording early. Keep audio storage and the sweep behind one component, in case the retention rule changes.
- The sweep cannot be guaranteed daily on iOS, because background time is granted by the system. Run it at app launch and in an opportunistic background task, so recordings are removed "at least" 24 hours after they were made, and usually soon after.
- How long an uploaded copy may exist is open. Our proposal ([E-023](decisions.md)): the original stays on the phone, only short clips are re-sent when analysis needs to check a passage, and each uploaded copy is deleted when its call ends. Transcripts also go to the cloud model for processing ([E-006](decisions.md)).

### 2. Transcription is queued and sits behind one `Transcriber` interface
Each result records which engine and model produced it, so engines can change without touching the rest of the app. A recording waits in the upload queue until the phone is online.

### 3. Transcription engine: a cloud vendor, with an on-device mode later
**Changed 2026-12-28 by Nir's decision ([E-019](decisions.md)).** This replaces the earlier proposal of on-device transcription by default.

- **First version (iPhone, English):** a cloud transcription vendor, chosen by the evaluation below. The audio is uploaded for the call and the vendor must keep nothing. Prices are in [capture-and-transcription.md](capture-and-transcription.md#option-e-cloud-transcription-apis-first-version): roughly $0.04 to $0.36 per hour on the cheaper to mid-priced vendors, so a heavy user costs about $0.60 to $5.40 a month.
- **Vendor requirements:** zero retention of audio, no training or human review on our data, a data-processing agreement, and ideally short-lived client credentials so the audio goes straight from the phone to the vendor without crossing our servers ([E-020](decisions.md)). Retention claims have not been checked for any vendor yet, so this is the first thing to verify.
- **On-device later:** Apple's `SpeechAnalyzer` (iOS 26 and later) and Whisper-family models stay as the engine for the private mode in which nothing leaves the phone.
- Why this fits: accuracy on messy speech matters more once audio is swept after 24 hours, and the cloud engines are the most accurate. The cost is that the most personal data, a person's voice and unfiltered words, now reaches a third party, which makes consent and vendor terms the main risk.
- Open: should the phone fall back to on-device transcription when it has been offline for a long time? It would let the audio be swept on time and give the user results sooner, at the cost of lower accuracy and a second engine to maintain. See open question 8.

### 4. Processing is a staged, re-runnable pipeline
Ingest, clean, classify (four types, detected automatically, see [E-013](decisions.md)), extract per type, merge into the directory. Synthesis (conclusions, action items, digests) comes later, as a workflow over stored artifacts, not in the first version ([E-017](decisions.md)). Raw inputs are never overwritten, and each stage records its model and prompt version. See [content-processing.md](content-processing.md).

### 5. Processing models: hybrid, with the cloud doing merge and synthesis
**Confirmed by Nir (2026-12-26):** transcripts may go to a cloud model with consent. Ship with cloud processing and add a private, on-device-only mode later on the same pipeline when it is good enough.

- On-device for cheap private steps: classification, titling, name redaction.
- A strong cloud model for extraction, merge and synthesis, because small on-device models are weak at keeping a directory consistent over months and at writing a good reflection, and the on-device context windows are small.
- This needs an honest privacy line in the product: audio is sent to a transcription vendor and transcripts to a model provider, each with consent, minimal content, and no-training and zero-retention terms. Consent covers both ([E-021](decisions.md)). Keeping the directory the user's own is about where it lives and that it is exportable, not about nothing ever leaving the phone. This is the decision most worth Nir's attention, because it shapes the pitch.
- A bring-your-own-key option is cheap to add and fits the GPL-3.0 licence.

### 6. Storage: SQLite plus generated, editable Markdown
SQLite holds immutable inputs, results and indexes. Markdown files are the portable, user-editable view, with the pipeline writing only machine-owned sections. See [content-processing.md](content-processing.md#option-3-database-plus-markdown-view-recommended).

### 7. Scheduling: process soon after recording when online, catch up later
Opportunistic background work (charging or Wi-Fi), plus catch-up on app open. Do not promise a result within minutes on iOS. Show per-recording status.

## What these decisions rest on

- Mobile is the primary product, and capture needs to be one gesture.
- Recording and processing are separated in time on purpose. This is the product's differentiator, so there is no live feedback while recording.
- Processing quality on the directory (merge and synthesis) matters more than raw transcription accuracy, since an LLM can repair small transcription errors from context but cannot recover a topic that was merged wrongly.

## On-device-only mode (later)

- Transcription would move to the phone (Apple's engine on iOS 26 and later, or a Whisper-family model), so audio never leaves the phone.
- Processing would use on-device models only: classification and per-recording summaries are feasible, merge and synthesis would be noticeably weaker and would need chunking to fit small context windows. Device support would be limited to recent phones.
- It would work as a "private mode" built on the same pipeline, since stages and storage do not change, only the model behind each stage.

## Risks and unverified items

| Risk | Why it matters | How to settle it |
|---|---|---|
| Lock-screen and background recording on iOS | The fastest capture path is the one developers report failing (audio session activation errors, Live Activity start errors) | Prototype the Action Button and Lock Screen control on real devices before building anything else |
| Android microphone foreground service from a Quick Settings tile (later phase) | New background-start limits on recent Android versions (unverified) | Prototype when Android is planned |
| Cloud transcription accuracy on real rants | Public benchmarks use clean read speech, and audio is swept after 24 hours | The evaluation below, comparing several vendors |
| Audio reaches a third party | Voice and emotional content leave the phone ([E-019](decisions.md)) | Zero-retention and no-training terms, a data-processing agreement, direct upload where possible, plain-language consent ([E-020](decisions.md), [E-021](decisions.md)) |
| Vendor limits | File size, length and credential support are unverified | Check each vendor before choosing; chunk at pauses if needed |
| Whisper hallucinations on long silences | Rants have pauses | Voice-activity detection plus checks in the evaluation |
| Audio is lost with the phone, or not yet processed | Audio is not stored on our side and is swept after 24 hours ([E-014](decisions.md), [E-015](decisions.md)); a rant queued offline can wait days | Transcripts are kept and later synced, so the directory survives. Only the last day of audio is at risk. iCloud device backup may hold it, but is not relied on |
| A bad transcript cannot be redone after 24 hours | The sweep removes the audio ([E-015](decisions.md)) | Coverage check, confidence scores, user correction, and an engine chosen by the evaluation |
| Recording not processed within 24 hours | Audio is kept until processing is done ([E-022](decisions.md)), so a stuck recording keeps audio on the phone | Retry, warn the user, let them discard by hand ([E-024](decisions.md)) |
| Going back to the recording needs a phone that is reachable | Server-run processing in phase 2 would have no audio | Phone-only audio with clips re-sent on demand ([E-023](decisions.md), confirmed); holding audio on our cloud is ruled out |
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
7. ~~What happens to a recording more than 24 hours old with no saved transcript?~~ Answered, then corrected: keep it until processing is done, retry, and warn the user ([E-022](decisions.md)).
8. **Should the phone transcribe on-device when it has been offline for a long time?** Our lean: not in the first version, to keep one engine, and show the user that rants are waiting. Revisit if offline gaps turn out to be common.
9. **Which vendor?** Settled by the evaluation above, with zero audio retention and no training as conditions.
10. ~~Where does the audio wait while analysis can still go back to it?~~ Phone only with clips re-sent on demand, or held temporarily on our cloud until processing is done. Answered: phone only, with clips re-sent on demand ([E-023](decisions.md)).

## Next step: a small evaluation before building

1. Collect or record 10 to 15 sample rants of 1 to 30 minutes in realistic conditions (walking, car, kitchen, quiet room), in English.
2. Run each through three or four cloud transcription vendors, with Apple `SpeechAnalyzer` and one Whisper-family model as the on-device baseline. Compare error rate on a hand-corrected sample, behaviour in silences, long-file limits, and retention and no-training terms. The vendor with the best accuracy and acceptable terms wins.
3. Classify each sample automatically and compare with a hand label. Judge whether wrong or mixed cases are rare enough to rely on, or whether users should tag their own rants.
4. Run the same transcripts through the extract and merge steps on a cloud model and on an on-device model. Judge whether the resulting directory entries are correct and useful after five or six recordings.
5. Test going back to the recording: let the analysis flag doubtful spans, re-transcribe only those clips, and check whether results improve enough to justify the extra step.
6. Prototype one-gesture capture on iPhone (Action Button and Lock Screen).

The results settle decisions 3 and 5 (vendor and processing model), and whether classification needs user tags, with data and not guesses.
