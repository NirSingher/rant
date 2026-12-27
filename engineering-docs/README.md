# Engineering docs

Status: living index · Updated: 2026-12-27

**Start here:** [conclusions.md](conclusions.md) for what we decided and why, then [architecture.md](architecture.md) for how it fits together. Everything decided is logged in [decisions.md](decisions.md).

## Index

| Doc | Question it answers | Status | Updated |
|---|---|---|---|
| [decisions.md](decisions.md) | What have we decided, and is it confirmed? | Living log | 2026-12-27 |
| [conclusions.md](conclusions.md) | What is the recommended approach for recording and processing, and what is risky? | Proposed | 2026-12-27 |
| [architecture.md](architecture.md) | What are the components, the data model, the accounts and sync plan, and the build phases? | Proposed | 2026-12-27 |
| [capture-and-transcription.md](capture-and-transcription.md) | How do we record quickly on a phone, and how do we turn audio into text? | Options | 2026-12-27 |
| [content-processing.md](content-processing.md) | How do transcripts become the directory, where do models run, how is it stored? | Options | 2026-12-27 |

## Find it by topic

| If you are looking for | Go to |
|---|---|
| Action Button, Lock Screen or shortcut recording | [capture-and-transcription.md](capture-and-transcription.md#1-capture) |
| Transcription engines, accuracy, price per hour | [capture-and-transcription.md](capture-and-transcription.md#2-transcription) |
| Rant types and what gets extracted from each | [content-processing.md](content-processing.md#1-pipeline) |
| On-device vs cloud models, privacy trade-off | [content-processing.md](content-processing.md#2-where-processing-runs) |
| When processing runs (background, catch-up) | [content-processing.md](content-processing.md#3-when-processing-runs-the-deferred-part) |
| How the directory is stored, Markdown vs database | [content-processing.md](content-processing.md#4-how-the-directory-is-stored) |
| Login, backend, model proxy | [architecture.md](architecture.md#components) |
| Sync, multi-device, Android | [architecture.md](architecture.md#accounts-and-sync-phase-2-designed-now-built-later) |
| Build order and spikes | [architecture.md](architecture.md#phases) |
| Risks and unverified claims | [conclusions.md](conclusions.md#risks-and-unverified-items) |
| Open questions | [conclusions.md](conclusions.md#open-questions-for-nir) |

## Product constraints these docs assume

Product vision, mission and specs live in [product-docs](../product-docs/README.md). The constraints that shape the engineering:

- The iPhone app is the most important surface, and it comes first.
- Capture is a shortcut that is easy to trigger and records raw audio. It does not need to be interactive. The recording stays on the phone only and never goes to the cloud; transcripts and everything derived from them are kept.
- Processing happens later, not while the user is talking.
- Four rant types, grouped by whether the analysis would be the same: vent (including therapy prep), journal/memory/story, brainstorm, plan/decision.
- The product is the directory: topics, needs and stories that build up over time, with the context kept. "Rant turns what you say into context you own."
- No commitment to a therapeutic path yet.

## What "offline" means here

1. **Deferred.** Processing runs after recording, possibly using the network. The conclusions rest on this reading.
2. **Without a connection.** Everything runs on the phone. A later mode ([E-006](decisions.md)).

## Evidence quality

Facts about vendors, prices and benchmarks were gathered on 2026-12-26 from vendor documentation and third-party write-ups. Public benchmarks use clean read speech and will not match rambling in a noisy room. Items marked **unverified** need checking before anyone builds on them. The planned evaluation is in [conclusions.md](conclusions.md#next-step-a-small-evaluation-before-building).

## How to add a doc

1. Name it in kebab-case, with no numbers in the file name.
2. Open with a title, then one line: `Status: ... · Updated: YYYY-MM-DD`.
3. Add a row to the index table above and, if the doc answers a common question, a row to "Find it by topic".
4. Record any decision in [decisions.md](decisions.md) with the next `E-` number. When a decision changes, mark the old row superseded and add a new one.
