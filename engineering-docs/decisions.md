# Engineering decisions

Status: living log · Updated: 2026-12-27

One row per decision. **Confirmed** means Nir decided it. **Proposed** means it is the current recommendation and nobody has objected. When a decision changes, mark the old row **superseded** and add a new row, so the history stays readable.

| ID | Date | Decision | Status | Source |
|---|---|---|---|---|
| E-001 | 2026-12-26 | Original audio is the source of truth, kept long term. | Superseded by E-012 | [conclusions](conclusions.md), [capture-and-transcription](capture-and-transcription.md) |
| E-002 | 2026-12-26 | Transcription sits behind one `Transcriber` interface that records which engine and model made each result. | Proposed | [capture-and-transcription](capture-and-transcription.md) |
| E-003 | 2026-12-26 | The first platform is iPhone. Android comes later. | Confirmed | [architecture](architecture.md) |
| E-004 | 2026-12-26 | English only at launch. | Confirmed | [architecture](architecture.md) |
| E-005 | 2026-12-26 | Transcribe on the phone with Apple's `SpeechAnalyzer`, which sets a minimum of iOS 26. Cloud transcription and a Whisper-family fallback are later options. | Confirmed (iOS 26 minimum); engine proposed | [capture-and-transcription](capture-and-transcription.md), [architecture](architecture.md) |
| E-006 | 2026-12-26 | Transcripts may be sent to a cloud model for processing, with consent. An on-device-only mode comes later on the same pipeline. | Confirmed | [content-processing](content-processing.md), [conclusions](conclusions.md) |
| E-007 | 2026-12-26 | Processing is a staged, re-runnable pipeline: ingest, clean, classify (four types), extract, merge. Synthesis is added later as a workflow (E-017). Raw inputs are never overwritten. | Proposed | [content-processing](content-processing.md) |
| E-008 | 2026-12-26 | The directory is stored in SQLite, with generated Markdown files as the editable, portable view. | Proposed | [content-processing](content-processing.md) |
| E-009 | 2026-12-26 | Data is local-first and sync-ready from the first version (stable IDs, immutable inputs, change tracking). Accounts and sync are built in a later phase. | Confirmed (direction) | [architecture](architecture.md) |
| E-010 | 2026-12-26 | The first version has a login gate (Sign in with Apple). It authenticates calls to a thin backend that proxies the cloud model, so no model keys ship in the app. | Proposed | [architecture](architecture.md) |
| E-011 | 2026-12-26 | Processing starts soon after recording when the phone is online, with opportunistic background work and catch-up when the app opens. No promise of a result within minutes. | Proposed | [content-processing](content-processing.md) |
| E-012 | 2026-12-26 | The recording is not kept. Transcripts, tags, summaries, conclusions and other processed artifacts are kept. Audio is saved to disk in short segments while recording and deleted once its transcript is safely saved (that timing is our reading). Extracted items link to transcript spans. | Superseded by E-014 | [conclusions](conclusions.md), [capture-and-transcription](capture-and-transcription.md) |
| E-013 | 2026-12-26 | Rant type is detected and classified automatically. We measure accuracy, then decide whether users must tag their own rants. | Confirmed | [content-processing](content-processing.md), [conclusions](conclusions.md) |
| E-014 | 2026-12-27 | Recordings are kept on the phone and are never uploaded to or stored on our cloud. Transcripts, tags, summaries and conclusions are kept as before. Audio is not synced through our servers. The user's own iCloud device backup may carry it. Cloud transcription is not offered while this holds. | Confirmed (not on our cloud; user's iCloud device backup is fine); manual deletion proposed | [conclusions](conclusions.md), [capture-and-transcription](capture-and-transcription.md) |
| E-015 | 2026-12-27 | A daily sweep removes recordings more than 24 hours old from the phone. Transcripts and derived artifacts are kept. | Confirmed | [conclusions](conclusions.md), [capture-and-transcription](capture-and-transcription.md) |
| E-016 | 2026-12-27 | The sweep never removes a recording whose transcript is not saved and complete. The recording is retried and the user is warned. | Confirmed | [conclusions](conclusions.md) |
| E-017 | 2026-12-27 | Everything the pipeline produces is a stored, typed artifact. Synthesis (conclusions, action items, digests) will be a workflow that reads a selection of artifacts and writes new ones, run when the user chooses. It is not built in the first version, which only builds the artifact boundary (matches product P-023). Other workflows, processes or products can be added later through the same boundary. | Proposed | [architecture](architecture.md) |
| E-018 | 2026-12-27 | "Offline" means not in real time. Recording works without a connection and is queued. Processing assumes a connection and runs when the phone is online. | Confirmed | [README](README.md#what-offline-means-here), [content-processing](content-processing.md#3-when-processing-runs-not-in-real-time) |
