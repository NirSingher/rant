# Engineering docs

Status: living index · Updated: 2026-12-27

**Start here:** [conclusions.md](conclusions.md) for what we decided and why, then [architecture.md](architecture.md) for how it fits together. Everything decided is logged in [decisions.md](decisions.md). To find something by topic, use [index.md](index.md).

## Index

| Doc | Question it answers | Status | Updated |
|---|---|---|---|
| [decisions.md](decisions.md) | What have we decided, and is it confirmed? | Living log | 2026-12-27 |
| [index.md](index.md) | Where do I find a specific topic, such as Action Button capture, sync or risks? | Living index | 2026-12-27 |
| [conclusions.md](conclusions.md) | What is the recommended approach for recording and processing, and what is risky? | Proposed | 2026-12-27 |
| [architecture.md](architecture.md) | What are the components, the data model, the accounts and sync plan, and the build phases? | Proposed | 2026-12-27 |
| [capture-and-transcription.md](capture-and-transcription.md) | How do we record quickly on a phone, and how do we turn audio into text? | Options | 2026-12-27 |
| [content-processing.md](content-processing.md) | How do transcripts become the directory, where do models run, how is it stored? | Options | 2026-12-27 |

## Product constraints these docs assume

Product vision, mission and specs live in [product-docs](../product-docs/README.md). The constraints that shape the engineering:

- The iPhone app is the most important surface, and it comes first.
- Capture is a shortcut that is easy to trigger and records raw audio. It does not need to be interactive. The recording stays on the phone until its processing is done, then is swept after 24 hours, and is never stored on our cloud. The analysis can go back to the original recording when something does not make sense. When a queued rant uploads, the audio goes to a transcription vendor and is not kept by rant. Transcripts and everything derived from them are kept.
- Processing happens later, not while the user is talking.
- Four rant types, grouped by whether the analysis would be the same: vent (including therapy prep), journal/memory/story, brainstorm, plan/decision.
- The product is the directory: topics, needs and stories that build up over time, with the context kept. "Rant away, rant will pick up the threads."
- Rant days and processing days are separate. Some days the user rants. Other days, when ready, they process everything they said into conclusions, action items and more. Later, the artifacts of rants should be usable by other processes, workflows or products, so the design keeps a clean extension point for that ([E-017](decisions.md), [architecture.md](architecture.md#extension-point-workflows-over-rant-artifacts)).

## What "offline" means here

Settled by Nir (2026-12-27, [E-018](decisions.md)): **offline means "not in real time".** It does not mean "without a connection".

- Recording always works without a connection.
- Transcription and processing assume a connection. A recording waits in a queue until the phone is online, then it is uploaded, transcribed and processed.
- Nothing happens while the user is talking. Results arrive after, in their own time.
- A fully on-device mode with no connection, including on-device transcription, is a separate, later option ([E-006](decisions.md)).

## Evidence quality

Facts about vendors, prices and benchmarks were gathered on 2026-12-26 from vendor documentation and third-party write-ups. Public benchmarks use clean read speech and will not match rambling in a noisy room. Items marked **unverified** need checking before anyone builds on them. The planned evaluation is in [conclusions.md](conclusions.md#next-step-a-small-evaluation-before-building).

## How to add a doc

1. Name it in kebab-case, with no numbers in the file name.
2. Open with a title, then one line: `Status: ... · Updated: YYYY-MM-DD`.
3. Add a row to the index table above and, if the doc answers a common question, a row to the topic table in [index.md](index.md).
4. Record any decision in [decisions.md](decisions.md) with the next `E-` number. When a decision changes, mark the old row superseded and add a new one.
