# User flows

Status: proposed · Updated: 2026-12-26

The simple paths a person takes through the first version, written from the person's side. Each flow lists what they do, what rant does, and what can go wrong. The flows assume the scope in [v1-scope.md](v1-scope.md). Anything the screen says is a draft.

## The whole loop

```mermaid
flowchart LR
    A[First launch: sign in, consent] --> B[Capture: one press, talk, stop]
    B --> C[Saved on phone, queued until processing can run]
    C --> D[Processing later: transcribe, classify, extract, merge]
    D --> E[Directory grows]
    E --> F[Browse, correct, ask for perspective]
    F --> B
```

The loop is the product. Capture is the part the person does every day. Everything after it happens without the person asking.

## Flow 1: First launch

**Goal:** get the person to the first recording with the fewest screens, while being honest about where their words go.

1. The person opens rant. A short screen says what it does in one line: "Say it out loud. Rant keeps it, sorts it, and gives it back when you ask."
2. **Login gate:** sign in (proposed: Sign in with Apple, see [v1-scope.md](v1-scope.md#the-login-gate)).
3. **Microphone permission** is requested with a reason: "To record what you say."
4. **Consent screen**, in plain language: "To sort your rants, rant sends your recording to be turned into text, and then sends the text to an AI model. Our copy is deleted straight after it is turned into text, and we never keep it. The original stays on your phone for a day, or longer if your rant has not been processed yet. (Your own iCloud backup may include it, if you have it on.) We never train models on your words. You can turn this off and still record." Buttons: Allow, Not now. (The sentence about training is proposal P-011 and must be confirmed before it appears.)
5. The person lands on the record screen with the shortcut instructions: "Set your Action Button to rant" and a link to do it.

**What can go wrong:**
- Sign-in fails or is slow. The person is told, and can retry. Once signed in, later launches do not need the network.
- The person declines microphone permission. The app explains it cannot work without it and links to Settings.
- The person chooses "Not now" on consent. Recording works, and processing waits until they allow it. The directory stays empty and the app says why.

## Flow 2: Capture a rant

**Goal:** from "I want to say this" to recording in one gesture.

1. The person presses the Action Button (or the Lock Screen control, or the in-app button). The phone may be locked.
2. Recording starts. A clear indicator shows it is recording, with a timer. Nothing speaks back.
3. The person talks, as long as they like.
4. They press the same button again, or stop in the app. A short confirmation appears: "Saved. Rant will sort it later."
5. The recording appears in the list with a status: **waiting**. None of this needs a connection. A rant recorded on a plane or in a tunnel is saved the same way and queued (P-026).

**What can go wrong, and what rant does:**
- The phone cannot start recording from the lock screen. Rant shows a notification that opens the app ready to record, and the experiment [action-button-capture](experiments/action-button-capture.md) measures how often this happens.
- A call or alarm interrupts. What was recorded is saved, and the person is told the recording ended early.
- The phone runs out of space or battery. Audio is saved in short pieces as it is recorded, so earlier pieces survive.
- The person forgets to stop. The app shows an ongoing indicator and stops after a maximum length (to be set from the [length trials](experiments/recording-length-trials.md)), keeping what it has.

The person is never asked to name, label or categorize anything at this point.

## Flow 3: Processing happens later

**Goal:** turn each recording into entries in the directory with no work from the person.

1. The recording is uploaded for transcription (P-027). The cloud copy is deleted straight after each transcription. The original stays on the phone until processing is done, so that the analysis can go back to it if something does not make sense: the phone cuts out the doubtful passage, sends that clip again, and deletes it after (P-028). If a clip is needed and the phone is offline, the rant stays partly processed until it can send it. Both that and the rest of processing need a connection, so when the phone is offline the recording stays queued, and it is uploaded and processed when a connection is available (soon after recording if online, otherwise when charging or on Wi-Fi, otherwise at next app open).
2. Rant detects the rant type automatically (the person does not tag it), extracts topics, needs, stories and decisions for that type, and merges them into the directory (the pipeline is in [engineering-docs](../engineering-docs/README.md)).
3. The audio stays on the phone until the daily sweep removes recordings older than 24 hours (P-020, P-021). The recording's status moves from **waiting** to **transcribed** to **done**. Optionally a quiet notification says "Rant sorted 3 recordings", with no content in it.

**What can go wrong:**
- No connection or consent not given. Status stays **queued**, with the reason shown ("waiting for a connection" or "waiting for your permission"). The recording is processed when the reason goes away. The daily sweep leaves a recording alone until its processing is done, so no rant is lost (P-021, P-022, P-028).
- Processing fails. Status shows **needs retry** and rant retries later. The audio is still on the phone, so a failure can be retried. A recording over 24 hours old whose processing is not done is skipped by the sweep (P-022, P-028), for example one queued offline for days. Processing keeps retrying, and the person sees a warning on that recording, for example "This rant is not processed yet. It is kept on your phone until it is." The wording is a draft.
- A recording was classified wrongly. The person can change its type (Flow 5). How often this happens is what the [classification experiment](experiments/rant-type-classification.md) measures.

## Flow 4: Browse the directory

**Goal:** see what has built up and trust it.

1. The person opens the directory. The first view lists topics, needs and stories, newest and most frequent first, with the type filter.
2. They open an item, for example "Worried about the job change". It shows a short summary, how often it came up, and a timeline of the rants it came from.
3. Under the summary they see **their own words**, each passage marked with the date. A play button plays the matching audio from the phone, but only for recordings under 24 hours old. Older passages show the transcript only. Anything the AI inferred is shown differently from what the person said.
4. They can follow a link from one item to a related item, for example from a topic to the need underneath it.

**What can go wrong:**
- The directory is empty or thin. The app says how many recordings it needs before patterns appear, and what is still waiting.
- An item is wrong. See Flow 5.

## Flow 5: Correct the directory

**Goal:** the person stays in charge of the result.

1. From any item, the person can rename it, merge it with another, split it, move a passage to another item, change a rant's type, or delete it.
2. Rant remembers the correction, so the same mistake is not made when later rants are merged.

Corrections apply to rant's organization only. The person's original recording and words are not edited.

## Flow 6: Ask for perspective

**Goal:** feedback arrives when the person wants it, not before.

1. On a topic, a period (for example "this month"), or the whole directory, the person taps **Ask rant**.
2. They choose what they want, or accept a default for the rant type: for a vent, patterns and what has shifted; for a plan, options and what to prune; for a journal, a story thread. (The exact list of reflections is open, see [decisions.md](decisions.md#open-questions).)
3. Rant writes a reflection that cites the passages it used.
4. The person can keep it as part of the directory, export it, or discard it.

Rant never sends a reflection unprompted in v1.

## Flow 7: Export and delete

Proposed (P-012), included in v1 only if Nir confirms it.

1. In Settings the person taps **Export**. Rant produces a folder of Markdown files (transcripts, tags, summaries and the directory) and opens the share sheet.
2. In Settings the person taps **Delete everything**, confirms, and rant deletes any remaining audio, the transcripts and the directory from the phone and asks the vendors to delete anything they still hold (see the open question on cloud retention in [decisions.md](decisions.md#open-questions)).

## Flows left out of v1

- Signing in on a second device and syncing.
- The process side: a day set aside to work through everything said and end with conclusions and action items (P-023).
- Sharing a topic or a reflection with a therapist or a friend.
- Capture from the Apple Watch or a widget.
