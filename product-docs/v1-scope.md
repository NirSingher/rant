# First version scope

Status: proposed, built on confirmed decisions P-002 to P-006 · Updated: 2026-12-26

What the first version includes and what it leaves out on purpose. The aim is the smallest app that lets us test whether the idea works, not a finished product.

## Confirmed constraints

- **iPhone first** (P-003), on **iOS 26 or later** (P-016). No Android in the first version.
- **Rant keeps transcripts and derived items** (P-018). **Audio is uploaded for transcription and deleted from the cloud straight after each transcription. The original stays on the phone until processing is done** (P-020, P-027, P-028). A daily sweep removes recordings more than 24 hours old from the phone, but not before their processing is done (P-021, P-022). The person's own iCloud device backup may include the audio.
- **English only** (P-004). Transcription, processing and the interface are English.
- **Mobile is the main surface** (P-002).
- **Cloud processing with consent first** (P-005), on-device mode later.
- **A login gate, but accounts and sync are built later** (P-006).
- **Capture is raw and not interactive** (P-008).

## In the first version

| Area | What is included | Flow |
|---|---|---|
| Login gate | The app asks the person to sign in before use. See below. | [Flow 1](user-flows.md#flow-1-first-launch) |
| Consent | A plain-language screen before any transcript is sent to a cloud model. Declining still allows recording. | [Flow 1](user-flows.md#flow-1-first-launch) |
| Capture | One-press recording from the Action Button, a Lock Screen control, and an in-app button. Audio saved on the phone straight away, removed by the daily sweep after 24 hours (kept longer if not yet processed). | [Flow 2](user-flows.md#flow-2-capture-a-rant) |
| Recording without a connection | Recording always works with no connection. The recording waits in a queue and is uploaded and processed when the phone is online (P-026, P-027). The person sees which recordings are queued. | [Flow 2](user-flows.md#flow-2-capture-a-rant) |
| Processing | Transcription, then automatic classification into the four types (P-017), extraction, and merge into the directory, run after the recording. | [Flow 3](user-flows.md#flow-3-processing-happens-later) |
| Directory | A browsable list of topics, needs and stories. Each item opens to the person's own words from the transcript, with the audio to play while it still exists (about a day). | [Flow 4](user-flows.md#flow-4-browse-the-directory) |
| Correction | The person can rename, merge, move or delete items, and change a rant's type. | [Flow 5](user-flows.md#flow-5-correct-the-directory) |
| Reflection on request | A button that asks rant for perspective on a topic or on a period. Never automatic. | [Flow 6](user-flows.md#flow-6-ask-for-perspective) |
| Export and delete | Export the directory as Markdown and delete everything. Included if P-012 is confirmed. | [Flow 7](user-flows.md#flow-7-export-and-delete) |

## Left out on purpose

| Not in v1 | Why |
|---|---|
| Account backend and sync across devices | Built later. The architecture leaves room for it; see [engineering-docs](../engineering-docs/README.md). |
| Android | iPhone first. |
| Other languages | English only to start. |
| Live or in-conversation feedback | Goes against the core insight that speaking and feedback are separate. |
| The process side: working through everything said to reach conclusions and action items, and any other workflow that uses the artifacts | Added later (P-023). See below. |
| Sharing with a therapist or anyone else | Not part of the first version. |
| On-device-only processing mode | Planned later on the same pipeline. |
| Apple Watch, widgets, other capture triggers | One trigger done well comes first. |
| Collaboration, sharing, social features | Not part of the concept. |
| Book or story export tools | Needs a working directory first. The Markdown export is the bridge. |

## The login gate

Confirmed (P-006): the first version has only a login gate. Accounts and sync are part of the architecture plan and are implemented later.

Proposed (P-013), because the confirmed decision does not say what the gate talks to:

- The gate uses a real sign-in provider, so that the identity created now is the one sync attaches to later. Sign in with Apple is the natural choice on iPhone.
- In v1 the gate identifies the person to the app. The gate itself stores no rant content on a server. What processing sends (audio for transcription, then text) is covered by P-027 and the consent screen.
- The first sign-in needs a connection. After that, the gate must not block recording on a missing network, so that a rant is never lost because sign-in is slow or the phone is offline.

Open: the sign-in provider, and whether the gate should appear before the first recording or after it. The proposal is before, because that is what "gate" means and because it keeps the first-launch flow short.

## Leaving room for the process side

Confirmed direction (P-023): a second side will use the artifacts of rants for another workflow, so that the person can rant on some days and process on others. Nothing of it is built in v1. To keep it cheap to add later, v1 should:

- store every artifact (transcript, type tag, summary, conclusion, directory item) as plain Markdown the person owns, as the [engineering docs](../engineering-docs/README.md) propose;
- keep each item linked to the transcript passage it came from, so a later process can cite its sources;
- keep the pipeline in separate stages, so a new stage can be added at the end without changing capture.

## What "done" looks like for v1

v1 is useful when all of these hold. These are proposals, and the experiments give each a way to be measured.

1. The person can start recording with one press from a locked iPhone, reliably. ([experiment](experiments/action-button-capture.md))
2. A recording of up to the longest length we support is transcribed and processed correctly. ([experiment](experiments/recording-length-trials.md))
3. After a few weeks of use, the directory shows connections the person agrees with and did not already see. ([experiment](experiments/connecting-the-dots.md))
4. Rant detects the type of a rant correctly often enough that the person does not need to tag it. ([experiment](experiments/rant-type-classification.md))
5. The person never loses a rant: a recording that has not been fully processed is skipped by the sweep and retried, with a warning to the person (P-022, P-028).
