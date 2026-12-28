# Concept

Status: confirmed core, proposals marked · Updated: 2026-12-26

What rant is, who it is for, and why it exists. The longer discussion that led here is in the [purpose, mission and value doc](https://claude.ai/artifact/Xo5MPPCFrNZ7RGoxi95n45); this file is the version kept with the code.

## One sentence

Rant is a person's place to think out loud, whenever and wherever they are, and to keep what comes out of it.

## The problem

People work through feelings, plans and stories by talking. Today that speech either vanishes, or ends up as one long transcript or chat thread that nobody reopens. The thinking is done, but nothing builds on it.

## The core insight

The time you want to rant is not the time you want feedback.

People rant when something is on their mind, which is rarely when someone is ready to respond. A therapy hour forces speaking and feedback into one fixed slot. A voice chat with an assistant forces them into one conversation. Rant separates them: capture at any moment with no one answering, then ask for perspective when you are ready for it.

## Not in real time

Whenever these docs say processing happens "offline" or "later", they mean **not in real time**: rant does not respond while the person is speaking (P-026, confirmed).

- **Recording needs no connection.** The person can record anywhere, at any time.
- **Processing assumes a connection.** Transcribing and sorting a rant happens when the phone is online, because the recording is uploaded for transcription (P-027). A recording made without a connection waits in a queue and is uploaded and processed when it can be.
- **Nothing in the first version works as a fully disconnected mode.** A private on-device mode is planned later (P-005), but the first version does not rely on it.

## Mission

**Rant away, rant will pick up the threads.**

It catches the tidbits, turns abstract thoughts into clear, concrete ones, and connects the dots when you need them.

The tagline has changed twice. It first read "turns what you say into context you own". Nir dropped that on 2026-12-27 because "context" is a use of what rant produces and not what rant does. A second version, "gives what you say a shape you can come back to", was replaced the same day by the current line. The line says two things: the person can ramble freely (and on their own days), and rant does the work of finding and keeping the threads. Ownership is still a commitment (the third one below), though it is no longer part of the line.

## Picking up the threads

What "picking up the threads" means in practice: taking what the person says from loose to solid, in three moves:

1. **Catch the tidbits.** A passing remark, a name, a worry, an idea said once and forgotten.
2. **Make the abstract concrete.** Vague feelings and half-formed thoughts become clear concepts, and then concrete items with actual mass: a topic, a need, a story, a decision, an action.
3. **Connect the dots when needed.** The items link to each other and to the words they came from, so that when the person wants an overview, a conclusion or a plan, the connections are already there, "in any way" they need them.

This is the bar the experiments test: [connecting the dots](experiments/connecting-the-dots.md) checks the third move, and [recording length](experiments/recording-length-trials.md) and [classification](experiments/rant-type-classification.md) check whether the first two hold up on real speech.

## Commitments

Three commitments follow from the mission:

1. **Capturing is effortless.** One shortcut, any moment, nothing to set up and nothing to answer.
2. **What accumulates is organized, traceable and editable.** Every item links back to the person's own words, and the person can correct it.
3. **The result belongs to the person.** It moves with them to any AI or writing tool.

## The product is the directory

Rant is not a recorder and not a chatbot. The product is the **directory**: a growing, visible body of topics, needs, stories and decisions built from every rant, with the surrounding detail kept and not only a summary.

Each new rant is added to what is already there. It can extend a topic, repeat a need, contradict something said earlier, or start something new. Over time the directory shows what keeps coming up, what changed, and what was said but never acted on.

## What the person can do with it

- **Look back.** See recurring topics, needs and stories, and how they changed.
- **Prune.** When someone is heading in too many directions, see which paths to keep and which to drop.
- **Plan.** Turn the same material into a plan or a decision with the trade-offs laid out, as strategic planning over time.
- **Tell the story.** Use it as the base for a journal that brings memories back, a story arc, or a book.
- **Get perspective on request.** Ask for a reflection when ready, not while still venting.

## Rant types

Status: the grouping principle is confirmed; the set of four is a starting point and open to change.

Fewer than ten types, kept minimal. Rants share a type when rant's analysis of them would be the same.

| Type | What the person is doing | What rant's analysis produces |
|---|---|---|
| Vent | Letting out what weighs on them (including preparing for a therapy session) | Emotions, triggers and recurring themes over time, and shifts in perspective |
| Journal and memory | Recounting the day, a period, or events from their life | A dated timeline with threads linking days, people and places; the base for a story arc or a book |
| Brainstorm | Throwing out ideas without filtering | Ideas clustered by theme, open questions and promising directions |
| Plan and decide | Thinking through strategy or a choice | Options, trade-offs, commitments, and paths to prune |

Confirmed (P-017): rant detects and classifies the type automatically, so capture stays one gesture. How accurate that is will be measured in the [classification experiment](experiments/rant-type-classification.md). Only if it is not accurate enough do we ask the person to tag their own rants.

## What rant keeps

Confirmed (P-018): rant keeps the transcript and everything produced from a rant after it is recorded: its type tag, summaries, conclusions, and the topics, needs and stories in the directory. 
Confirmed (P-020, P-027): **nothing is kept in rant's cloud.** The recording is uploaded to be transcribed, and the vendor's copy is deleted straight after each transcription. The audio does pass through the cloud for that moment. The original stays on the person's phone. The person's own iCloud device backup is fine: that is their cloud, not ours. Sending the audio and the transcript for processing needs the person's consent. Nir first said the recording should not be kept at all, then changed this on 2026-12-27 to keep it locally for now.

Confirmed (P-021): **a daily sweep removes recordings more than 24 hours old from the phone.** So the audio is a short-lived working copy. The transcript and everything derived from it are the lasting record. Because the sweep runs once a day, a recording lives between 24 and 48 hours in practice, unless the sweep is also run when the app opens (a proposal, since iOS does not guarantee a daily background job). Confirmed (P-022, amended by P-028): the sweep **skips a recording that has not been fully processed**. It is kept until processing is done, processing retries, and the person sees a warning, so no rant is lost.

Confirmed (P-028): **audio is kept until processing is done, and not only until it is transcribed.** Processing means transcription and analysis. If something does not make sense to the analysis, it can go back to the original recording and check. The original stays on the phone until then, and the sweep waits for it. When the analysis needs to check a doubtful passage, the phone cuts that clip out of the original, sends it to the vendor again, and deletes the clip after. Nothing waits in the cloud meanwhile. Analysis that needs a clip waits until the phone can send it, so a rant can stay partly processed until the phone is online.

Every item in the directory links to a passage of the transcript. The matching audio can be played only while it still exists, in the first day or so after the rant.

Consequences to keep in mind:

- **Transcription needs a connection.** The audio is uploaded, so a rant recorded offline has no transcript until the phone is online. Nir chose this because cloud transcription may be more accurate. The engine and vendor are an engineering decision, and the [length trials](experiments/recording-length-trials.md) compare them. On-device transcription stays possible for the later private mode.
- **A rant queued offline can outlive 24 hours.** It is not processed yet, so the sweep skips it (P-022, P-028) and the person sees a warning until it is uploaded and processed.
- **Vendor terms matter more.** Because audio passes through a vendor, its retention and no-training terms are part of the privacy promise. Those terms are not chosen yet.
- **The analysis can check the original.** While processing runs, an unclear passage can be re-transcribed from the phone's copy, so the transcript does not have to be perfect first time. This costs a second upload for that clip, and a wait when the phone has no connection. Once processing is done and the sweep has run, there is no audio left to redo it from. The [length trials](experiments/recording-length-trials.md) measure how often that check is needed.
- **The person gets a window to check.** For about a day they can replay a passage and compare it with the transcript, then the audio goes.
- **Audio does not pile up on the phone.** Long recordings no longer need storage controls.
- **The privacy line has to be honest about the upload:** your voice is sent to be turned into text and our vendor's copy is deleted straight after. The original stays on your phone. A copy stays on your phone for about a day, and in your own iCloud backup if you have one. Avoid "never leaves your phone" and "never sent to us", which are untrue.

## Where processing runs

Confirmed (P-005, P-027): processing is in the cloud first. The audio is uploaded for transcription and the transcript is sent to an AI model, both only with the person's consent. A private on-device mode follows on the same pipeline once it is good enough. The technical reasoning is in [engineering-docs](../engineering-docs/README.md).

The honest consequence is that "yours" means the directory lives with the person and can leave with them. It does not mean nothing ever leaves the phone. The consent screen has to say this plainly (see [user-flows.md](user-flows.md#flow-1-first-launch)).

## Two sides: rant now, process later

Rant is built around two kinds of day. On some days the person wants to rant and nothing else. On other days they are ready to process everything they said: reach conclusions, action items, a plan, a draft.

- **The rant side** is the first version: capture, then organizing what was said into the directory.
- **The process side** comes later. It takes the artifacts of the rants (transcripts, type tags, summaries, conclusions, the directory) and feeds them to another process, workflow or product use case. The first version does not build it.

What the first version does about it is keep the artifacts in a form other workflows can read: plain Markdown the person owns, with every item linking to the passage it came from. See [v1-scope.md](v1-scope.md#leaving-room-for-the-process-side).

Examples of what the process side could be, none of them decided: a weekly review that ends in action items, preparing for a therapy session, turning a topic into a plan, a chapter draft, or a blog post.

## What rant is not (yet)

- **Not a live conversation.** The first version does not talk back while the person is speaking.
- **Not a notes app.** It does not ask the person to organize anything by hand.
- **Not a general voice assistant.** It does not answer questions about the world.

## Who it is for

Not yet validated. The people Nir has described are: someone who wants to vent without burdening anyone and to see patterns later; someone ordering strategy over time and pruning paths; someone collecting memories and stories toward a book; and someone preparing for a therapy session. The first version should be built and tested with a small number of real people from the first two groups. See the [experiments](experiments/README.md).

## Risks to keep in view

- **The large assistants add similar organizing.** Voice capture and summaries are no longer a moat. The defensible parts are separation in time, trust, and portability. See [difference-from-chat-assistants.md](difference-from-chat-assistants.md).
- **People may not reopen the directory.** The test of the whole idea is whether someone returns to it a month later. The third experiment is built to find out early: [connecting-the-dots.md](experiments/connecting-the-dots.md).
- **Emotional content raises the bar on privacy.** Cloud processing is acceptable only with clear consent and honest wording.
