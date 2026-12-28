# Architecture plan

Status: proposed · Updated: 2026-12-27

How the pieces fit, in phases. It builds on the decisions in [decisions.md](decisions.md) and the options in [capture-and-transcription.md](capture-and-transcription.md) and [content-processing.md](content-processing.md).

## Scope for the first version

- **iPhone only.** Native Swift and SwiftUI. No cross-platform framework until Android is on the table.
- **English only.**
- **Audio stays on the phone until processing is done, and then for up to 24 hours from recording, and is never stored on our cloud** ([E-014](decisions.md), [E-015](decisions.md), [E-022](decisions.md)). It is uploaded only to a transcription vendor, for each transcription call, and the vendor keeps nothing ([E-019](decisions.md)). Transcripts and derived artifacts are kept and later synced.
- **Rant type is detected automatically** ([E-013](decisions.md)).
- **Login gate in place from day one.** Users sign in before using the app. Accounts exist so the app can call the cloud model safely. Sync does not exist yet.
- **Minimum iOS 26** (confirmed by Nir). It was needed for Apple's on-device engine, which is no longer the transcription default ([E-019](decisions.md)), so the minimum could be lowered if reach needs it. Keep iOS 26 until there is a reason to change.

## Components

```
iPhone app (Swift)                          Backend (thin, phase 1)
┌──────────────────────────┐                ┌──────────────────────────┐
│ Capture  Action Button,  │                │ Auth: verify Sign in     │
│          Lock Screen,    │                │   with Apple, issue      │
│          widget, Shortcut│                │   session tokens         │
│ Audio store (local only, │                │ Credentials: short-lived │
│   m4a segments)          │  audio, direct │   keys for the vendor    │
│ Upload queue ────────────┼──────┐         │ Model proxy: forwards    │
│ Pipeline runner  ────────┼──────┼────────▶│   requests to the LLM,   │
│ Local DB (SQLite)        │      │         │   rate limits per user,  │
│ Markdown view (files)    │◀─────┼─────────┤   keeps no audio or      │
└──────────────────────────┘ text │ results │   transcripts            │
                                  ▼         └──────────────────────────┘
                          Transcription vendor
                          (zero retention)
```

- The app owns capture, the upload queue, the local database and the directory.
- The backend in phase 1 holds an account record and usage counters, issues short-lived vendor credentials, and forwards model calls. It stores no audio, transcripts or directory content. That keeps the privacy promise simple and the backend small.
- The model provider and the transcription vendor are both behind our backend's credentials, so either can change without an app update. Both must have zero-retention and no-training terms.

### Transcription path

Nir decided on 2026-12-28 that transcription happens in the cloud and the audio is not stored by rant ([E-019](decisions.md)).

1. The app records to local segments. No connection is needed.
2. A recording enters the upload queue. When the phone is online, the app asks our backend for a short-lived credential (this is where the login gate matters) and uploads the audio straight to the vendor. A background upload session lets the upload finish with the app closed.
3. The vendor returns a timestamped transcript. The app checks it (not empty, covers the recorded length) and saves it. The recording now counts as transcribed, but not yet as processed.
4. The pipeline classifies, extracts and merges. If a step finds something that does not make sense, it can go back to the original recording (next section).
5. When processing is done and results are saved, the recording becomes eligible for the sweep. The sweep removes it once it is more than 24 hours old ([E-015](decisions.md), [E-022](decisions.md)).

The vendor must not keep the uploaded audio after its call ends. Audio is kept on the phone until processing is done, and never in our cloud ([E-014](decisions.md)).

### Going back to the recording

Nir's correction of 2026-12-28 ([E-022](decisions.md)): audio is kept until processing is done, so the analysis can go back to the original when something does not make sense. Examples: a garbled passage, a name the model is unsure of, two readings of one sentence, or a transcript that contradicts the rest of the rant.

How it works (confirmed by Nir on 2026-12-28, [E-023](decisions.md)):
- A processing step marks a doubtful span with its transcript timestamps and a reason.
- The phone cuts that span, plus a few seconds either side, from the original recording and sends only that clip to the transcription vendor again, possibly with a different model or setting.
- The result patches the transcript, and the affected extraction step runs again on that span. The patched transcript keeps a note that it was re-checked.
- Each uploaded clip is deleted when its call ends. Nothing sits in the cloud between calls, and our servers never hold audio.

What this needs: a phone that is reachable while processing runs, so in phase 1 the phone drives processing (it already does, because the backend is stateless). Spans are small, so the extra cost is tiny.

**Conflict with server-run processing in phase 2.** Overnight processing without the app open would have no audio to go back to, since the phone is not reachable and our cloud holds none. Options: the server asks the phone for clips when it next connects (processing stalls until then), the server processes from the transcript only and skips go-back, or the server holds the audio temporarily until processing is done. The last one breaks "never stored on our cloud", and Nir chose phone-only audio with clips re-sent on demand, so it is ruled out. Server-run processing in phase 2 therefore either waits for the phone or works from the transcript alone.

**Stalled or failing processing** ([E-024](decisions.md)):
- A recording is only swept after processing is done. A rant queued offline, or one whose processing keeps failing, keeps its audio on the phone.
- Failed calls retry with backoff when the connection returns.
- The user is warned when a recording is still unprocessed after 24 hours, and again after a longer time. The user can discard the audio by hand, or export it.
- There is no automatic deletion cap, so no rant is lost. Storage is bounded by how many rants are stuck, and the app shows the space used.

Choices and open itemsChoices and open items ([E-020](decisions.md)):
- **Direct upload vs pass-through.** Direct upload means our servers never see audio, which fits "never on rant's cloud" best. It needs a vendor that supports short-lived client credentials or pre-signed uploads (**unverified**, check each vendor). A pass-through proxy that streams and stores nothing is the fallback, but audio then does cross our servers in transit.
- **File size limits and chunking.** Vendors cap file size and length (**unverified**). A one-hour AAC file is small, but if a vendor needs chunks, cut at pauses with voice-activity detection or overlap the chunks so words are not split.
- **A rant queued offline can wait days.** The sweep does not remove it until processing is done ([E-022](decisions.md)), so the phone may hold audio for longer than 24 hours. Show the user that rants are waiting for a connection.

### Why the login gate does real work in phase 1

Putting a model or vendor key in the app would let anyone extract it and run up our bill. So the app talks to our proxy, and the proxy needs to know who is calling to limit abuse and cost. Sign in with Apple gives that with little friction. Apple's rules expect it to be offered if any other third-party sign-in is offered (**unverified**, check current App Store guidelines).

## Data model, sync-ready from day one

Sync is a later phase, but it is cheap to prepare for now and expensive to retrofit. Rules for the local database:

1. **Stable IDs.** Every record has a UUID (a time-ordered kind such as UUIDv7) created on the device. No auto-increment keys.
2. **Immutable inputs.** Transcripts and extraction results are written once and never edited. Audio is stored only locally and is not part of sync ([E-014](decisions.md)). A re-run creates a new version that points to the old one. Immutable data syncs without conflicts.
3. **Derived data is rebuildable.** Directory summaries and timelines are machine-written from the inputs, so they can be regenerated after a sync and need no conflict handling.
4. **User edits are the only mutable data.** Notes, renames, merges and splits by the user are stored as small change records (who, when, what), not as overwritten rows.
5. **Change tracking on every table.** `created_at`, `updated_at`, `device_id`, a soft-delete marker (tombstone), and a schema version.
6. **No file paths as identity.** Markdown files refer to records by ID, so files can move between devices.

## Accounts and sync (phase 2, designed now, built later)

| Option | How it works | Pros | Cons |
|---|---|---|---|
| CloudKit (private database) | Records and files sync through the user's iCloud | No servers to run, the data lives in the user's own iCloud, good fit for a directory the user keeps | Apple-only, which blocks Android and web later; limited server-side processing |
| Own backend | Phone syncs changes to our server (database plus object storage) | Works for any platform, enables server-run processing, one source for the pipeline | We run and secure it, and we hold user data |
| File sync (iCloud Drive folder of Markdown) | Sync the Markdown view only | Simple, portable | Does not carry history or provenance well; conflict-prone |

**Proposal:** an own backend for phase 2. Reasons: Android is planned, and a server enables a better processing model. Today the phone must stay awake enough for iOS to grant background time. Once transcripts live on the server, the pipeline can finish overnight without the app, which fits the "feedback later" product idea. Revisit CloudKit if Android is dropped.

Audio stays on the phone, so it is never synced through our servers. The user's own iCloud device backup may include it, which Nir confirmed is fine. That keeps the heaviest and most private data out of sync. Sync carries transcripts, labels, summaries and the user's edits. A second device would get the text but not the original audio, which is gone from the phone after 24 hours anyway ([E-015](decisions.md)).

## Extension point: workflows over rant artifacts

Nir wants two modes of use: rant on some days, and on other days process everything that was said into conclusions, action items and more. He also wants to be able to add a further side later, where the artifacts of rants feed another process, workflow or product use case. We do not know what those will be, so the design only has to keep the door open.

The rule: **everything the pipeline produces is a stored, typed artifact, and anything that consumes artifacts goes through one boundary.**

- **Artifacts** are transcripts, labels, extracted items, entity summaries and timelines, digests. Each has a stable ID, a type, a version, the model and prompt that made it, and links back to the transcript spans it came from ([data model rules](#data-model-sync-ready-from-day-one)).
- **A workflow** reads a selection of artifacts (by time range, topic, rant type or entity) and writes new artifacts. Examples: a weekly digest, "conclusions and action items from the last two weeks", a story arc, a therapist brief, a plan with pruned branches.
- **Synthesis is the first workflow to add, and it is not in the first version.** The product docs leave the process side (conclusions, action items) out of v1 and only leave room for it (P-023). So v1 builds the artifact boundary and the per-recording pipeline (transcribe, classify, extract, merge). When the process side is built, it runs on demand or on a schedule the user sets, so "process when I am up to it" needs nothing extra.
- **Workflows use the same model proxy and the same local store.** A new workflow is a prompt, a selection query and an output type, not a new subsystem.
- **Outside consumers come later.** Because artifacts are plain, typed and exportable (Markdown view, JSON export), another product could read them without access to the app's internals. Do not design a public API now. Only keep artifacts self-describing and workflows behind one interface.

This costs little now: typed artifacts and a way to select them in the local database. Nothing else of the process side is built in v1. It avoids rewriting the pipeline when the first new use case arrives.

## Phases

| Phase | Goal | Contents |
|---|---|---|
| 0. Spikes | Settle the risks before building | Action Button recording on a real iPhone; transcription on sample rants of several lengths; the "connecting the dots" check across several recordings. These match the three starting tests in the product docs. |
| 1. First version | A person can rant and get a useful directory | iPhone app, login gate, cloud transcription (audio uploaded, not stored), per-recording pipeline (classify, extract, merge) through the model proxy, local database with typed artifacts, Markdown export. No synthesis or process side yet |
| 2. Accounts and sync | The directory follows the user | Own backend with synced records, multi-device (iPad and Mac), server-run overnight processing, backup |
| Later (not scheduled) | The process side | Workflows over stored artifacts: conclusions, action items, digests, story arcs, and uses by other products ([P-023](../product-docs/decisions.md)). Needs only the artifact boundary built in phase 1 |
| 3. Wider reach | More users and modes | On-device-only private mode (including on-device transcription), Android, more languages |

Each phase should leave the app usable. Nothing in phase 1 should need to be thrown away in phase 2.

## Risks

See the risk table in [conclusions.md](conclusions.md#risks-and-unverified-items). The two that shape phase 0 are lock-screen recording on iOS and the quality of merge across recordings.
