# Experiment: Connecting the dots

Status: proposed, not yet run · Updated: 2026-12-26

## What it tries

Whether rant finds real connections between separate voice notes that the person agrees with, and finds ones they did not see. This is the central bet of the product: that a growing directory is worth more than a pile of transcripts or one chat's memory. If it does not hold up, the positioning in [difference-from-chat-assistants.md](../difference-from-chat-assistants.md) is wrong.

A connection is any of these:

| Kind | Example |
|---|---|
| Same thing, different words | "my manager" in one note and "Dana" in another are the same person |
| Recurring topic | The same worry appears in five notes across three weeks |
| Underlying need | Three unrelated complaints are all about not feeling heard |
| Contradiction | "I'm definitely taking the job" and, a week later, "I'm not sure I want to move" |
| A change over time | A fear that was loud in week one and is gone by week four |
| Callback | A memory from an old note that explains something said today |

## Setup

Two phases. The first is fast and gives early signal. The second is slow and is the real test.

### Phase A: planted connections (days)
- Build a corpus of about 20 voice notes from Nir, recorded over one to two weeks, or a mix of real notes and a few scripted ones.
- Before the run, Nir writes down a **key** of 8 to 12 connections that are really in the notes, across the kinds in the table, easy and hard.
- Corpus sizes to test: the first 5, 10, 20 notes, then more as they exist, to see how quality changes as the directory grows.

### Phase B: real use (a month)
- Nir and at least two other people use rant for four weeks with real rants, as many as they naturally make.
- No planted connections. The question is whether the directory shows things that are right and worth knowing.

### Variants to compare
- **Rant:** the pipeline described in [engineering-docs/content-processing.md](../../engineering-docs/content-processing.md), producing the directory.
- **Baseline 1: long context.** All the transcripts pasted into ChatGPT or Claude in one go, with "find connections, recurring themes, contradictions and changes over time between these voice notes". This is the strongest simple alternative, and rant must beat it.
- **Baseline 2: memory.** The same notes given to a chat assistant across separate sessions, with its memory on, then asked the same question. (Only if the assistant's memory can be used this way; record if it cannot.)

## How to run it

**Phase A**
1. Transcribe all the notes. Run rant's processing note by note, in the order they were recorded, as it would be used.
2. Run the baselines on the same transcripts.
3. For each variant, collect the connections it proposes. Hide which variant produced each one.
4. Nir rates each proposed connection (the rating scale is below).
5. Compare against the key to compute recall.

**Phase B**
1. Each week, show the person the directory's connections and ask them to rate a sample of 10 (or all if fewer).
2. Log whether they opened the directory without being asked.
3. After four weeks, ask the three questions below.

## What is measured

**Each proposed connection is rated by the person as one of:**
- **New and right:** correct, and I had not noticed it.
- **Right but obvious:** correct, but I already knew.
- **Wrong:** it is not true, or links things that are unrelated.
- **Right but useless:** true, and not worth knowing.

**Also measured**
- **Recall:** of the connections in the key, how many each variant found, by kind and by difficulty.
- **Traceability:** whether every connection cites the passages behind it, and whether the passages really say that. Judged by spot check.
- **Growth:** the same measures at 5, 10 and 20 notes.
- **Return (Phase B):** how many of the four weeks the person opened the directory without a prompt.
- **After four weeks, the person is asked:** (1) Did rant show you something about your own thinking you had not seen? (2) Would you miss it if it were gone? (3) Would you pay for it, or recommend it?

## What counts as success

Proposed thresholds, not agreed.

| Measure | Pass | Partial | Fail |
|---|---|---|---|
| Recall of the key, Phase A | 70% or more overall, and 90% or more of the easy ones | 50% to 70% | under 50% |
| Proposed connections rated wrong | 10% or fewer | 10% to 25% | over 25% |
| Proposed connections rated "new and right" | At least 1 in 4 | 1 in 10 to 1 in 4 | under 1 in 10 |
| Connections that cite their sources | 100%, and over 95% of those are accurate | 80% to 100% | under 80% |
| Rant against the long-context baseline, rated blind | Rated better on at least 60% of head-to-head comparisons, or equal on quality with the connections being kept, editable and growing | Within 10 points of the baseline | Baseline clearly better |
| Quality as the directory grows | No drop of more than 10 points in "wrong" or recall between 5 and 20 notes | Drop of 10 to 20 points | Drop over 20 points |
| Return, Phase B | Opens the directory unprompted in at least 3 of 4 weeks, and says they would miss it | 1 to 2 of 4 weeks | Never, or says it is not missed |

The last row is the one that decides whether the idea works. A directory that finds connections but is never reopened is a technical success and a product failure.

## What to do with the result

- **Pass:** build on the pipeline as planned and invest in the directory view.
- **Rant finds connections but the baseline matches it:** the value is not in finding them. Look at what remains different: that it keeps and grows them, traceability, time separation. Test whether those change behaviour before building.
- **Many wrong connections:** the pipeline merges too eagerly. Make it conservative and show uncertain links as suggestions the person confirms. Rerun.
- **Quality falls as notes accumulate:** the merge step does not scale. This is an engineering problem to fix before launch, because the product's promise is a directory that is better after months.
- **Found but never reopened:** the problem is not the analysis. Test a different way to bring the person back, such as the person asking for perspective (Flow 6) or a weekly summary, before building more.
- **Fail:** the central bet does not hold with this approach. Revisit the concept with Nir before more building.

## Results

Not run yet. Add a dated block here with the corpus size, the ratings table by variant, the recall by kind of connection, and the Phase B return log.
