# Engineering docs

Options and conclusions for how rant turns a recording into something useful. Written 2026-12-26, before any code exists.

| Doc | What it covers |
|---|---|
| [conclusions.md](conclusions.md) | The decisions, what each rests on, and what is still open. Start here. |
| [capture-and-transcription.md](capture-and-transcription.md) | Getting audio off a phone quickly and turning it into text: on-device vs cloud, per platform. |
| [content-processing.md](content-processing.md) | Turning transcripts into the "directory": pipeline, where models run, how the directory is stored. |

## Product constraints these docs assume

From the product discussion (see the project's purpose, mission and value doc):

- The mobile app is the most important surface.
- Capture is a shortcut that is easy to trigger and records raw audio. It does not need to be interactive, at least at first.
- Processing happens later, not while the user is talking. The time you want to rant is not the time you want feedback.
- Four rant types, grouped by whether the analysis would be the same: **vent** (including therapy prep), **journal/memory/story**, **brainstorm**, **plan/decision**.
- The product is the directory: topics, needs and stories that build up over time, with the context kept and not only a summary. "Rant turns what you say into context you own."
- No commitment to a therapeutic path yet. Nothing here depends on it.

## What "offline" means here

"Processing could be done offline" has two readings. The docs cover both and say which one each conclusion rests on.

1. **Deferred.** Processing runs after recording, whenever it is convenient (charging, on Wi-Fi, next app open). It may still call cloud services. This is the reading the conclusions mainly rest on.
2. **Without a connection.** Everything runs on the phone with no network. This is a stricter requirement and a possible later mode.

## Evidence quality

Facts about vendors, prices and benchmarks were gathered on 2026-12-26 from vendor documentation and third-party write-ups. Third-party benchmarks (for example LibriSpeech word error rates) use clean read speech and will not match rambling in a noisy room. Items marked **unverified** come from memory or a single secondary source and should be checked before anyone builds on them. The only way to settle the transcription question for real is the evaluation described in [conclusions.md](conclusions.md#next-step-a-small-evaluation-before-building).
