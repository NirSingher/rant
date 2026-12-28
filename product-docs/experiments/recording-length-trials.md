# Experiment: Recording length trials

Status: proposed, not yet run · Updated: 2026-12-26

## What it tries

How transcription and processing change as a rant gets longer, and where they stop being good enough. People ramble: a rant may be 30 seconds or an hour. The answer sets the maximum recording length, whether and how to split long recordings, how long the person waits, and what each recording costs.

It tests three things separately, because they can fail separately:

1. **Transcription:** are the words right, from the start to the end of a long recording?
2. **Extraction:** does processing find what was said, wherever in the recording it was said?
3. **Faithfulness:** does processing invent or distort things?

## Setup

- **Lengths:** about 1, 5, 15, 30 and 60 minutes.
- **Rant types:** at least one recording per type (vent, journal and memory, brainstorm, plan and decide) at each length from 5 minutes up. That is about 17 recordings.
- **Two kinds of recording:**
  - *Seeded.* Nir (or a volunteer) records a rant with 10 planted facts spread evenly across it, such as a person's name, a decision, a number, a need stated once, a date, and an emotional shift. They are written down beforehand and said in natural, rambling speech. This makes missed items measurable.
  - *Real.* Unscripted rants about real things. Nir marks afterwards what mattered. These are the more honest check but harder to score, so they are used mainly for the faithfulness and "did it feel right" checks.
- **Conditions:** mostly quiet, a few walking or in a car, since that is when people rant.
- **Variants to compare:**
  - Transcription: Apple on-device speech, and one cloud service (the options are in [engineering-docs](../../engineering-docs/capture-and-transcription.md)).
  - Processing: the whole transcript in one call, versus split into chunks (by silence and topic) and then merged. Both use the same cloud model and prompt.
  - Baseline: paste the same transcript into ChatGPT or Claude with a plain "summarize and list the key points" prompt.

## How to run it

0. **Keep the audio for the trial.** The app removes audio after 24 hours (P-021), but the trial needs it to re-run transcription and to hand-correct references. Keep the trial files in a private folder and delete them when the trial ends. Both cloud and on-device transcription are run, since the audio is uploaded for transcription (P-027) and on-device stays a candidate for the private mode.
1. Record everything on the prototype from the [capture experiment](action-button-capture.md) or any recorder that saves the full audio.
2. For each recording, transcribe with each engine. Log the time taken.
3. Hand-correct three 2-minute excerpts per recording (from the start, the middle and the end) to be the reference.
4. Run processing in both variants. Log time, cost and the output.
5. Score against the checklist below. Have a second person score a sample of 5 recordings to check the scoring is consistent.

## What is measured

**Transcription**
- Word error rate on each of the three excerpts, so that drift from start to end shows.
- Behaviour in long pauses and in noise (invented text, repeated text, dropped sections).
- Time to transcribe, as a multiple of the recording length, and for cloud engines the **upload time** on a good and a poor connection, and whether an interrupted upload resumes.

**Extraction**
- *Recall of planted facts:* how many of the 10 appear in the output, split by where they were said (first third, middle third, last third).
- *Type classification:* tracked here only as a side check. The full evaluation is in [rant-type-classification.md](rant-type-classification.md), which reuses these recordings.

**Faithfulness**
- Every item in the output must link to a passage and timestamp. Count items with no supporting passage, and items whose passage does not say that.
- Count wrong merges, where two different topics are combined.

**Practical**
- Total time from stopping the recording to "done".
- Cost per recording, and the cost of a heavy user (one 30-minute rant a day for a month).

## What counts as success

Proposed thresholds, not agreed. Cost needs real vendor prices at the time of the run, so its threshold is given as a placeholder.

| Measure | Pass | Partial | Fail |
|---|---|---|---|
| Word error rate on seeded excerpts | 10% or less, and no more than 3 points worse at the end than at the start | 10% to 20% | over 20%, or invented text in pauses |
| Recall of planted facts | 90% or more overall, and no third more than 10 points below the best third | 75% to 90% | under 75%, or a clear "lost in the middle" gap |
| Items without a supporting passage | 5% or fewer | 5% to 15% | over 15% |
| Wrong merges | None in the set | 1 to 2 | 3 or more |
| Time to done for a 30-minute rant | 10 minutes or less once the phone is online and the recording is at the front of the queue | 10 to 30 minutes | over 30 minutes |
| Cost of a heavy user for a month | At most the price we would be willing to charge for it (to be set, for example under a small fraction of a subscription price) | Within 2 times that | Over 2 times |

Audio is gone after processing and the sweep (P-021, P-028), so the transcript has to be right unless the analysis catches it while the audio still exists. Count how often the analysis needs a clip re-sent from the original, how long it waits for the phone to send it, and whether the second look fixes the problem. The engine that passes decides the transcription choice, and cloud is the default (P-027).

The pass line is applied to the length where the result holds, which gives the answer, not a single yes or no: "rant works well up to 30 minutes in one piece, and needs chunking beyond that".

## What to do with the result

- **Pass up to some length L:** set the maximum single-piece length to L. Longer recordings are split automatically. Record L in [v1-scope.md](../v1-scope.md) and the stop-after-maximum rule in [Flow 2](../user-flows.md#flow-2-capture-a-rant).
- **Chunking beats whole-transcript on recall or faithfulness:** make chunking the default and note it as an engineering decision.
- **Cloud transcription is much better than on-device:** that supports P-027. Record the gap, because it is the cost of the later private on-device mode.
- **Only on-device passes, or neither does:** take it to Nir, since P-027 assumed cloud transcription would be at least as accurate.
- **Fail even at 5 minutes:** processing quality is not good enough to build on. Change the model, the prompt or the approach before building more.
- **Cost fails:** consider cheaper models for early stages, on-device steps (the private mode), or a limit on recording length per day.

## Results

Not run yet. Add a dated block here with the table by length, the variant that won, and the longest length that passed.
