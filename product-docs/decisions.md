# Decisions

Status: living log · Updated: 2027-01-01

Every product decision, who made it, and whether it is settled. Only Nir confirms a decision. Rows marked **proposed** are suggestions that appear in the docs and are not yet agreed. Engineering decisions are in [engineering-docs/decisions.md](../engineering-docs/decisions.md).

| ID | Date | Decision | Status | Source doc |
|---|---|---|---|---|
| P-001 | 2026-12-26 | The product is named **rant**. ("rmbl" was considered and dropped.) | confirmed | [concept.md](concept.md) |
| P-002 | 2026-12-26 | The mobile app is the most important version. | confirmed | [v1-scope.md](v1-scope.md) |
| P-003 | 2026-12-26 | **iPhone first.** Android comes later. | confirmed | [v1-scope.md](v1-scope.md) |
| P-004 | 2026-12-26 | **English only** to start. | confirmed | [v1-scope.md](v1-scope.md) |
| P-005 | 2026-12-26 | Rant processes in the cloud first, with the person's consent before a transcript is sent to a model. A private on-device mode follows on the same pipeline. | confirmed | [concept.md](concept.md#where-processing-runs) |
| P-006 | 2026-12-26 | Accounts and sync are designed into the architecture but built later. The first version has only a **login gate**. | confirmed | [v1-scope.md](v1-scope.md#the-login-gate) |
| P-007 | 2026-12-26 | ~~Therapy is a possible future direction, not a commitment.~~ | **superseded** by P-023 | [concept.md](concept.md#two-sides-rant-now-process-later) |
| P-008 | 2026-12-26 | Capture is raw and does not need to be interactive. Processing happens later. Feedback comes when the person asks for it. | confirmed (direction) | [concept.md](concept.md#the-core-insight) |
| P-009 | 2026-12-26 | The product is the **directory** of topics, needs and stories that builds up from the person's rants, not a transcript or a chat. | confirmed (direction) | [concept.md](concept.md) |
| P-010 | 2026-12-26 | Four rant types, grouped by whether the analysis would be the same: vent, journal and memory, brainstorm, plan and decide. The set is a starting point and open to change. | confirmed (set open to change) | [concept.md](concept.md#rant-types) |
| P-011 | 2026-12-26 | Rant never trains models on recordings or transcripts, and says so in the product. | **proposed** | [difference-from-chat-assistants.md](difference-from-chat-assistants.md#5-portable-and-private) |
| P-012 | 2026-12-26 | The person can export their whole directory as plain Markdown and delete everything, at any time. | **proposed** | [difference-from-chat-assistants.md](difference-from-chat-assistants.md#5-portable-and-private) |
| P-013 | 2026-12-26 | The login gate uses a real sign-in provider (Sign in with Apple is the natural fit on iPhone) so later sync attaches to the same identity. No person's data is stored on a server by the gate itself. | **proposed** | [v1-scope.md](v1-scope.md#the-login-gate) |
| P-014 | 2026-12-26 | The first capture trigger is the iPhone Action Button, with a Lock Screen control as a second trigger. The in-app button always exists. | **proposed** | [experiments/action-button-capture.md](experiments/action-button-capture.md) |
| P-016 | 2026-12-26 | **iOS 26 is the minimum version.** | confirmed | [v1-scope.md](v1-scope.md#confirmed-constraints) |
| P-017 | 2026-12-26 | Rant **detects and classifies the rant type automatically**. We evaluate how accurate the classification is, and only then decide whether the person must tag their own rants. | confirmed (tagging decision deferred to the evaluation) | [experiments/rant-type-classification.md](experiments/rant-type-classification.md) |
| P-018 | 2026-12-26 | Rant keeps the transcript and everything processed from a rant afterwards: tags, summaries, conclusions and other derived items. The recording itself: see P-020, which replaces the first version of this decision. | confirmed | [concept.md](concept.md#what-rant-keeps) |
| P-019 | 2026-12-26 | ~~The audio is deleted once its transcript has been safely saved on the phone.~~ Our reading of Nir's first answer. | **superseded** by P-020 | [concept.md](concept.md#what-rant-keeps) |
| P-020 | 2026-12-27 | **The audio is kept on the phone, and nothing is kept in the cloud (P-028).** The person's own iCloud device backup is fine, because that is their cloud and not ours (Nir, 2026-12-27). The first version of this decision also said audio is never sent to the cloud, which P-027 replaced. How long the audio is kept is set by P-021. | confirmed (upload part superseded by P-027) | [concept.md](concept.md#what-rant-keeps) |
| P-021 | 2026-12-27 | **A daily sweep removes recordings more than 24 hours old from the phone.** Transcripts and everything derived from them stay. | confirmed | [concept.md](concept.md#what-rant-keeps) |
| P-022 | 2026-12-27 | **The sweep skips a recording that has not been fully processed.** It was first worded as "no saved transcript"; P-028 changed the condition to "processing not done". It is kept until processed, processing keeps retrying, and the person sees a warning. No rant is ever lost. | confirmed (condition amended by P-028) | [concept.md](concept.md#what-rant-keeps) |
| P-023 | 2026-12-27 | Rant is designed so that a **second side** can be added later: a process that uses the artifacts of rants (transcripts, tags, summaries, conclusions, the directory) for another process, workflow or product use case. The person rants on some days and processes everything, with conclusions and action items, on others. Not built in the first version, and no path is picked yet. | confirmed (direction) | [concept.md](concept.md#two-sides-rant-now-process-later) |
| P-024 | 2026-12-27 | ~~The mission line is "Rant gives what you say a shape you can come back to."~~ It replaced "turns what you say into context you own". | **superseded** by P-025 | [concept.md](concept.md#mission) |
| P-025 | 2026-12-27 | The mission line is **"Rant away, rant will pick up the threads."** Supporting line: it catches the tidbits, turns abstract thoughts into clear, concrete ones, and connects the dots when you need them. | confirmed | [concept.md](concept.md#mission) |
| P-026 | 2026-12-27 | **"Offline" means not in real time.** Processing assumes a connection. Recording works without one: a recording waits in a queue until it can be uploaded and processed. | confirmed | [concept.md](concept.md#not-in-real-time) |
| P-027 | 2026-12-28 | **The recording is uploaded for transcription and the vendor's copy is deleted straight after each transcription.** Audio does pass through the cloud, and Nir chose this over on-device transcription because it may be more accurate. Which engine and vendor is an engineering decision. | confirmed | [concept.md](concept.md#what-rant-keeps) |
| P-028 | 2026-12-28 | **Audio is kept until processing is done, not only until it is transcribed.** Processing means transcription and analysis. The original stays **on the phone** until processing is done, and the phone's daily sweep leaves a recording alone until then (changing the "no saved transcript" condition in P-022). Nothing sits in the cloud meanwhile: the vendor's copy goes straight after each transcription. If something does not make sense to the analysis, the phone cuts that passage out of the original, sends the clip to the vendor again, and deletes it after. Analysis that needs a clip waits until the phone can send it. | confirmed | [concept.md](concept.md#what-rant-keeps) |
| P-015 | 2026-12-26 | The early tests (Action Button capture, recording-length trials, connecting the dots, and rant-type classification) run as experiments before the app is built out. The first three are Nir's; the fourth was added after P-017, with the success thresholds in each doc. All thresholds are proposals. | **proposed** | [experiments/README.md](experiments/README.md) |
| P-029 | 2027-01-01 | The road ahead is five milestones (cheap proofs, capture to transcript, the directory, real use by a few people, go or change course), each ending in a gate. Risks are grouped as tech, UX and value, each with one question and about three experiments. The order and every threshold are proposals. | **proposed** | [milestones.md](milestones.md), [risks/README.md](risks/README.md) |

## Open questions

These have no answer yet. They are the ones most likely to change the docs.

1. ~~**Type selection.**~~ Answered by P-017: rant detects the type. Still open: whether the person must tag their own rants, to be decided from the [classification experiment](experiments/rant-type-classification.md).
2. **What is stored where, and for how long.** Partly answered by P-018 and P-020: derived items are kept, and audio stays on the person's device (and their own iCloud backup), never on rant's cloud. Still open: what the transcription and processing vendors retain of the audio and the transcript, and for how long (depends on the vendor; the aim is no storage and no training, see P-011), and the wording of the warning for a recording that cannot be transcribed (P-022 says there is one, not what it says). The question of what the sweep does with an untranscribed recording is answered by P-022. This is tied to the engineering decisions on storage and to P-011 and P-012.
3. **What feedback looks like and what triggers it.** On request only, on a schedule, or a gentle prompt? The first version could ship with request-only.
4. **Which capture triggers after the Action Button.** Lock Screen control, widget, watch, or a Shortcut. See [the capture experiment](experiments/action-button-capture.md).
5. **GPL-3.0 and a hosted product.** The repository is under GPL-3.0. Does that fit the plan for a hosted service and an App Store release? This needs a licensing check before the app is published.
6. ~~**Minimum iOS version.**~~ Answered by P-016: iOS 26.
7. **Which sign-in provider for the gate** (see P-013).
8. **Upload on cellular or Wi-Fi only?** Long recordings are large. Proposal: upload on any connection, with a setting to wait for Wi-Fi.
