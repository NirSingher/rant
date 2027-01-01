# Milestones

Status: proposed · Updated: 2027-01-01

The road from "an idea with docs" to "we know whether rant is worth building out". Every milestone ends in a **gate**: a question we can answer with evidence, and what we do if the answer is no. The risks behind each gate are in [risks/README.md](risks/README.md).

The order follows one rule: **test the thing that would kill the idea first, and spend as little as possible to do it.** Capture and the directory are the two things nothing else can make up for, so they come before polish, sync or a second platform.

All effort figures are rough guesses for one person building, and every threshold in the gates is a proposal, like the ones in [experiments/](experiments/README.md).

## Overview

| # | Milestone | What exists at the end | Main question | Risks tested |
|---|---|---|---|---|
| M0 | Cheap proofs | Throwaway prototypes and a pile of real rants. No real app. | Is there any reason to think this works? | T1, T2, T3, V1 (first look), V4 |
| M1 | Capture to transcript | A real app that records from one press, queues, uploads and shows a transcript. Login gate and consent. | Can a rant get from the person's mouth to text without being lost? | T1, T2, T4, U1, V3 |
| M2 | The directory | Classify, extract, merge, browse, provenance, correction. Nir uses it alone. | Does the directory make sense and stay sensible as it grows? | T3, U3, U4, V1 |
| M3 | Real use by a few people | A TestFlight build used for four weeks by about 10 people. | Do people come back, and do they trust it with real things? | U1, U2, V1, V2, V3, V4 |
| M4 | Go or change course | A decision, written in [decisions.md](decisions.md). | Build out, narrow, or stop? | All |

M0 and M1 overlap: the prototypes from M0 become the first code of M1, and Nir starts collecting real rants on day one.

## M0: Cheap proofs

**Goal:** find out before building the app whether the scary parts are as scary as they look.

**Do**
- Start recording real rants now with any recorder and keep them. Everything later needs them, and the connecting-the-dots experiment has the longest wait ([experiments/README.md](experiments/README.md#suggested-order)).
- Build the one-screen capture prototype ([Action Button capture](experiments/action-button-capture.md)). About a day or two.
- Run the transcription bake-off on 10 to 15 real rants ([T2](risks/tech.md#t2-transcription-on-real-rants), [recording length trials](experiments/recording-length-trials.md)).
- Run the pipeline by hand on pasted transcripts, with no app ([T3](risks/tech.md#t3-the-directory-stays-coherent), [connecting the dots, Phase A](experiments/connecting-the-dots.md)).
- Write the one-paragraph pitch and test it on a landing page ([V2](risks/value.md#v2-people-come-back)).

**Gate (proposed)**
- Capture starts a recording from a locked phone on at least 95% of presses, and no audio is lost in any interruption test.
- Transcripts are usable: word error rate under the bar set in the length trials, and names right often enough that the directory is not built on wrong names.
- On Nir's own notes, rant's pipeline finds at least half of the planted connections and is not clearly worse than pasting everything into a chat.

**If it fails**
- Capture fails: the product promise (one press) is not available on iOS in the form we want. Go to the fallback trigger, or reconsider the promise, before anything else.
- Transcription fails: change vendor, or accept shorter recordings. Not a reason to stop.
- The pipeline fails to beat a chat: the central bet is in doubt. Stop and revisit the concept with Nir ([what would change our mind](difference-from-chat-assistants.md#what-would-change-our-mind)).

## M1: Capture to transcript

**Goal:** a walking skeleton of the real thing that never loses a rant.

**Do:** native iOS app on iOS 26 (P-003, P-016); Action Button, Lock Screen control and in-app button; segments saved straight to disk; a queue that survives offline and app kills; the login gate (P-006); the consent screen; upload to the transcription vendor and a transcript shown per recording (P-027); the sweep that skips unprocessed audio (P-021, P-022, P-028); a visible status for every recording.

**Gate (proposed)**
- Two weeks of Nir's own daily use with zero lost rants.
- Median time from stopping a recording to seeing the transcript is acceptable to Nir, and the cost per heavy user is inside a budget we pick ([T4](risks/tech.md#t4-cost-and-background-processing)).
- The consent screen is understood by people who did not write it ([V3](risks/value.md#v3-people-trust-it-with-the-real-stuff)).

**If it fails:** fix capture and queue reliability before adding any processing. A lost rant is the fastest way to lose a person for good.

## M2: The directory

**Goal:** the product itself, for one user.

**Do:** automatic classification into the four types (P-017); extraction per type; merge into topics, needs and stories; the directory view with every item linking to the person's own words; rename, merge, move and delete; change a rant's type; Markdown export if P-012 is confirmed.

**Gate (proposed)**
- The directory built from Nir's first 20 real rants is mostly right: the "wrong merge" and "wrong connection" rates are under the thresholds in [connecting the dots](experiments/connecting-the-dots.md#what-counts-as-success).
- Nir corrects fewer than a small number of items per rant, so correction is a tweak and not a chore ([U3](risks/ux.md#u3-the-directory-is-understandable-and-not-a-chore)).
- The type classifier is right often enough to leave tagging out, or we have decided to ask ([U4](risks/ux.md#u4-the-four-types-fit-how-people-rant)).

**If it fails:** the merge step is the suspect. Make it conservative, show uncertain links as suggestions, and rerun, before showing it to anyone else.

## M3: Real use by a few people

**Goal:** the real test. Does rant earn a place in someone's week?

**Do:** TestFlight to about 10 people who rant already (journalers, people who talk to an assistant about their problems, people who record voice notes). Four weeks. The ask-for-perspective button (P-008, Flow 6) goes in. Log use, interview at week 1 and week 4, and run the comparison against a prompt-based workflow in a chat assistant ([V4](risks/value.md#v4-a-dedicated-app-beats-a-chat-assistant-with-a-good-prompt)). No sync, no Android, no extra triggers.

**Gate (proposed), the one that matters most**
- At least half of the testers are still recording in week 4.
- At least 40% say they would be very disappointed if rant went away.
- At least 3 of 4 weeks, the median tester opens the directory without being prompted.
- At least one in four connections shown is rated "new and right".

**If it fails:** the result names the next step more precisely than we can today. See [risks/README.md](risks/README.md#reading-the-results) for what each kind of failure means.

## M4: Go or change course

A short written decision, logged in [decisions.md](decisions.md), with the evidence from M0 to M3. The choices:

- **Build out:** accounts and sync (P-006), the on-device mode (P-005), a second platform, more triggers, and the process side (P-023), in an order the evidence suggests.
- **Narrow:** the evidence says one rant type or one use case carries the value, so the product becomes that.
- **Stop or rethink:** the central bet did not hold.

## What is deliberately not a milestone yet

Android, other languages, accounts and sync, the on-device-only mode, the process side, and a public launch. Each is in [v1-scope.md](v1-scope.md#left-out-on-purpose) as left out on purpose, and each is cheaper to decide once M3 has produced evidence.
