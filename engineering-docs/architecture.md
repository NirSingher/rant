# Architecture plan

Status: proposed · Updated: 2026-12-27

How the pieces fit, in phases. It builds on the decisions in [decisions.md](decisions.md) and the options in [capture-and-transcription.md](capture-and-transcription.md) and [content-processing.md](content-processing.md).

## Scope for the first version

- **iPhone only.** Native Swift and SwiftUI. No cross-platform framework until Android is on the table.
- **English only.**
- **Audio stays on the phone for 24 hours and never goes to our cloud** ([E-014](decisions.md), [E-015](decisions.md)). Transcripts and derived artifacts are kept and later synced.
- **Rant type is detected automatically** ([E-013](decisions.md)).
- **Login gate in place from day one.** Users sign in before using the app. Accounts exist so the app can call the cloud model safely. Sync does not exist yet.
- **Minimum iOS 26** (confirmed by Nir). Apple's `SpeechAnalyzer` needs it, so no Whisper-family fallback is needed in the first version.

## Components

```
iPhone app (Swift)                              Backend (thin, phase 1)
┌────────────────────────────┐                  ┌──────────────────────────┐
│ Capture   Action Button,   │                  │ Auth: verify Sign in     │
│           Lock Screen,     │                  │   with Apple, issue      │
│           widget, Shortcut │                  │   session tokens         │
│ Audio store (local only,   │
│   m4a segments)            │                  │ Model proxy: forwards    │
│ Transcriber (SpeechAnalyzer)│   HTTPS + token  │   requests to the LLM,   │
│ Pipeline runner  ──────────┼─────────────────▶│   rate limits per user,  │
│ Local DB (SQLite)          │                  │   keeps no transcripts   │
│ Markdown view (files)      │◀─────────────────┤ Usage and abuse limits   │
└────────────────────────────┘   structured     └──────────────────────────┘
                                 results
```

- The app owns capture, transcription, the local database and the directory.
- The backend in phase 1 holds an account record and usage counters, and forwards model calls. It stores no transcripts or directory content. That keeps the privacy promise simple and the backend small.
- The model provider is behind our proxy, so providers can change without an app update. The provider must have zero-retention or no-training terms.

### Why the login gate does real work in phase 1

Putting a model key in the app would let anyone extract it and run up our bill. So the app talks to our proxy, and the proxy needs to know who is calling to limit abuse and cost. Sign in with Apple gives that with little friction. Apple's rules expect it to be offered if any other third-party sign-in is offered (**unverified**, check current App Store guidelines).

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
| 1. First version | A person can rant and get a useful directory | iPhone app, login gate, on-device transcription, per-recording pipeline (classify, extract, merge) through the model proxy, local database with typed artifacts, Markdown export. No synthesis or process side yet |
| 2. Accounts and sync | The directory follows the user | Own backend with synced records, multi-device (iPad and Mac), server-run overnight processing, backup |
| Later (not scheduled) | The process side | Workflows over stored artifacts: conclusions, action items, digests, story arcs, and uses by other products ([P-023](../product-docs/decisions.md)). Needs only the artifact boundary built in phase 1 |
| 3. Wider reach | More users and modes | On-device-only private mode, optional cloud transcription, Android, more languages |

Each phase should leave the app usable. Nothing in phase 1 should need to be thrown away in phase 2.

## Risks

See the risk table in [conclusions.md](conclusions.md#risks-and-unverified-items). The two that shape phase 0 are lock-screen recording on iOS and the quality of merge across recordings.
