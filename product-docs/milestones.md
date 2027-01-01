# Milestones

Status: proposed, built on Nir's own words that the app will probably be built anyway · Updated: 2027-01-01

The road from "an idea with docs" to "we know how far rant should go, and for whom". Every milestone ends in a **gate**: a question we can answer with evidence, and what we change if the answer is no. The risks behind each gate are in [risks/README.md](risks/README.md).

## Two questions, not one

Nir said (2027-01-01) that this will probably go ahead anyway, because it is an app he needs. So the experiments do not decide **whether rant exists**. They decide two other things:

1. **Does it work for Nir?** A tool for one person, who is forgiving, knows how it works, and can fix it. This is answered first and by Nir alone, with his own rants. Whatever the answer, the work continues, and the answer decides what to fix first.
2. **Is it a product for other people?** Strangers who are less patient, have not read these docs, and need a reason to stay. This is answered only by other people, from M3 on, and it decides how far to build: a polished launch, a narrower product, or a tool that stays Nir's.

Because of this, the gates below do not end in "stop". They end in "fix this next", and only the product gates (M3 and M4) can say "this stays personal". The risk docs mark each risk by who it matters to: **Nir alone**, **others only**, or **both**. See [risks/README.md](risks/README.md#who-each-risk-matters-to).

The order follows one rule: **test the thing that would hurt most first, and spend as little as possible to do it.** Capture and the directory are the two things nothing else can make up for, so they come before polish, sync or a second platform. Everything in M0 to M2 is worth building even if M3 says the product is not for others, because it is what Nir needs.

All effort figures are rough guesses for one person building, and every threshold in the gates is a proposal, like the ones in [experiments/](experiments/README.md).

## Overview

| # | Milestone | What exists at the end | Main question | For whom | Risks tested |
|---|---|---|---|---|---|
| M0 | Cheap proofs | Throwaway prototypes and a pile of real rants. No real app. | Which parts are hard, so we build those first? | Nir | T1, T2, T3, V1 (first look), V4 |
| M1 | Capture to transcript | A real app that records from one press, queues, uploads and shows a transcript. Login gate and consent. | Can a rant get from the person's mouth to text without being lost? | Nir | T1, T2, T4, U1, V3 |
| M2 | The directory | Classify, extract, merge, browse, provenance, correction. Nir uses it alone. | Does the directory make sense and stay sensible as it grows? | Nir | T3, U3, U4, V1 |
| M3 | Real use by a few people | A TestFlight build used for four weeks by about 10 people. | Do other people come back, and do they trust it with real things? | Others | U1, U2, V1, V2, V3, V4 |
| M4 | How far, and for whom | A decision, written in [decisions.md](decisions.md). | Build out for others, narrow, or keep it personal? | Both | All |

Nir is the user for M0 to M2, and M2 ends with Nir using the app daily. M0 and M1 overlap: the prototypes from M0 become the first code of M1, and Nir starts collecting real rants on day one.

## M0: Cheap proofs

**Goal:** find out before building the app which parts are hard, so that they are built first and not last. Since the app is needed anyway, this is about order and cost, not about whether to start.

**Do**
- Start recording real rants now with any recorder and keep them. Everything later needs them, and the connecting-the-dots experiment has the longest wait ([experiments/README.md](experiments/README.md#suggested-order)).
- Build the one-screen capture prototype ([Action Button capture](experiments/action-button-capture.md)). About a day or two.
- Run the transcription bake-off on 10 to 15 real rants ([T2](risks/tech.md#t2-transcription-on-real-rants), [recording length trials](experiments/recording-length-trials.md)).
- Run the pipeline by hand on pasted transcripts, with no app ([T3](risks/tech.md#t3-the-directory-stays-coherent), [connecting the dots, Phase A](experiments/connecting-the-dots.md)).
- Optional, and only if Nir wants to learn about other people early: a one-paragraph pitch on a landing page ([V2](risks/value.md#v2-people-come-back)). It does not affect the build.

**Gate (proposed): what we learn**
- Capture starts a recording from a locked phone on at least 95% of presses, and no audio is lost in any interruption test.
- Transcripts are usable: word error rate under the bar set in the length trials, and names right often enough that the directory is not built on wrong names.
- On Nir's own notes, rant's pipeline finds at least half of the planted connections and is not clearly worse than pasting everything into a chat. If it is worse, Nir's own answer to "why not just use my assistant" is what to fix before building the directory.

**If it fails**
- Capture fails: the one-press promise is not available on iOS in the form Nir wants. Use the best fallback trigger and change the promise, before anything else. The app is still built.
- Transcription fails: change vendor, or accept shorter recordings.
- The pipeline fails to beat a chat: the central bet is in doubt. The app is still worth building for capture and keeping, but the directory's design and the positioning need rethinking with Nir first ([what would change our mind](difference-from-chat-assistants.md#what-would-change-our-mind)).

## M1: Capture to transcript

**Goal:** a walking skeleton of the real thing that never loses a rant.

**Do:** native iOS app on iOS 26 (P-003, P-016); Action Button, Lock Screen control and in-app button; segments saved straight to disk; a queue that survives offline and app kills; the login gate (P-006); the consent screen; upload to the transcription vendor and a transcript shown per recording (P-027); the sweep that skips unprocessed audio (P-021, P-022, P-028); a visible status for every recording.

**Gate (proposed): what we learn**
- Two weeks of Nir's own daily use with zero lost rants.
- Median time from stopping a recording to seeing the transcript is acceptable to Nir, and the cost per heavy user is inside a budget we pick ([T4](risks/tech.md#t4-cost-and-background-processing)).
- The consent screen is understood by someone who did not write it. Nir has already accepted cloud processing, so this is a check for the product, not for Nir ([V3](risks/value.md#v3-people-trust-it-with-the-real-stuff)).

**If it fails:** fix capture and queue reliability before adding any processing. A lost rant is the fastest way to lose a person for good.

## M2: The directory

**Goal:** the product itself, for one user.

**Do:** automatic classification into the four types (P-017); extraction per type; merge into topics, needs and stories; the directory view with every item linking to the person's own words; rename, merge, move and delete; change a rant's type; Markdown export if P-012 is confirmed.

**Gate (proposed): what we learn**
- The directory built from Nir's first 20 real rants is mostly right: the "wrong merge" and "wrong connection" rates are under the thresholds in [connecting the dots](experiments/connecting-the-dots.md#what-counts-as-success).
- Nir corrects fewer than a small number of items per rant, so correction is a tweak and not a chore ([U3](risks/ux.md#u3-the-directory-is-understandable-and-not-a-chore)).
- The type classifier is right often enough to leave tagging out, or we have decided to ask ([U4](risks/ux.md#u4-the-four-types-fit-how-people-rant)).

**If it fails:** the merge step is the suspect. Make it conservative, show uncertain links as suggestions, and rerun, before showing it to anyone else. End of M2: Nir uses it daily, which is also the first real answer to "does it work for Nir".

## M3: Real use by a few people

**Goal:** the real test of whether rant is a product for other people. It does not decide whether the app exists. Does rant earn a place in someone else's week?

**Do:** TestFlight to about 10 people who rant already (journalers, people who talk to an assistant about their problems, people who record voice notes). Four weeks. The ask-for-perspective button (P-008, Flow 6) goes in. Log use, interview at week 1 and week 4, and run the comparison against a prompt-based workflow in a chat assistant ([V4](risks/value.md#v4-a-dedicated-app-beats-a-chat-assistant-with-a-good-prompt)). No sync, no Android, no extra triggers.

**Gate (proposed), the one that matters most for the product**
- At least half of the testers are still recording in week 4.
- At least 40% say they would be very disappointed if rant went away.
- At least 3 of 4 weeks, the median tester opens the directory without being prompted.
- At least one in four connections shown is rated "new and right".

**If it fails:** the app stays Nir's, and the result names the next step more precisely than we can today. See [risks/README.md](risks/README.md#reading-the-results) for what each kind of failure means.

## M4: How far, and for whom

A short written decision, logged in [decisions.md](decisions.md), with the evidence from M0 to M3. Nir's own use continues whichever is chosen. The choices:

- **Build out for others:** accounts and sync (P-006), the on-device mode (P-005), a second platform, more triggers, and the process side (P-023), in an order the evidence suggests.
- **Narrow:** the evidence says one rant type or one use case carries the value, so the product becomes that.
- **Keep it personal:** the evidence says the value is real for Nir and does not carry to others. Rant stays his tool, with no launch work, and the login gate and consent screen can be simplified.

## What is deliberately not a milestone yet

Android, other languages, accounts and sync, the on-device-only mode, the process side, and a public launch. Each is in [v1-scope.md](v1-scope.md#left-out-on-purpose) as left out on purpose, and each is cheaper to decide once M3 has produced evidence.
