# Experiment: Action Button capture

Status: proposed, not yet run · Updated: 2026-12-26

## What it tries

Whether one press of the iPhone Action Button starts a recording quickly and reliably, including with the phone locked, and whether the person feels it is easier than the alternatives. Capture that takes more than one gesture breaks the first commitment in the [concept](../concept.md#mission).

This is the riskiest technical part of capture. The engineering docs note that developers report failures when starting audio from the lock screen or the background on iOS (audio session errors, Live Activity start errors), so it is checked first on real devices and not assumed.

## Setup

- **Prototype:** a tiny iOS app with one App Intent that starts recording to disk in short segments, and the same intent offered as an Action Button action, a Lock Screen control and an in-app button. No transcription, no processing, no sign-in. About a day of work.
- **Devices:** at least two iPhones with an Action Button, on the oldest and newest iOS versions rant plans to support. Also one iPhone without an Action Button, to test the Lock Screen control alone.
- **Baseline:** the Action Button pointed at a ChatGPT or Claude voice mode, and at Apple's Voice Memos, on the same phone. (Whether each can be mapped to the Action Button needs checking on the device. If one cannot, record that.)

## How to run it

### Part A: Reliability by situation
For each situation, press the trigger 20 times and log the result of each press as: recording started, started late, failed. A press counts as "started" only if audio is on disk.

| # | Situation |
|---|---|
| 1 | Phone locked, in a pocket, screen off |
| 2 | Phone locked, screen on |
| 3 | Phone unlocked, on the home screen |
| 4 | Phone unlocked, inside another app (including a full-screen video) |
| 5 | Music or a podcast playing |
| 6 | Wired or Bluetooth headphones connected |
| 7 | Low Power Mode on |
| 8 | Right after a restart, before first unlock |
| 9 | App force-quit beforehand |
| 10 | Do Not Disturb or a Focus mode on |

### Part B: Speed
For each of the first four situations, say a fixed phrase ("one two three four five") the instant you press, 10 times. Measure:

- **Start latency:** time from press to first audio written to disk (logged by the prototype).
- **Clipping:** how much of the phrase is missing at the start in the saved audio.

Compare against the baseline apps with the same phrase.

### Part C: Surviving trouble
For 10 recordings each, trigger these during a recording and check the audio is saved up to that point:

- An incoming phone call
- Switching apps
- Locking the phone
- A Siri or alarm interruption
- Plugging in or unplugging headphones
- Force-quitting the app
- Letting a recording run for 30 minutes, then stopping it

### Part D: How it feels
Give the prototype to Nir and 4 more people for a week, with the Action Button set to it. At the end ask:

1. How many times did you start a recording?
2. Did you ever mean to record and not manage to? What happened?
3. Compared with how you would normally do it (voice memo, chat app, typing), was it easier, the same, or harder?

## What is measured

- Success rate per situation.
- Median and 95th percentile start latency.
- Audio lost at the start of a recording.
- Recordings lost or truncated in Part C.
- Number of rants started per person in the week.

## What counts as success

Proposed thresholds, not agreed:

| Measure | Pass | Partial | Fail |
|---|---|---|---|
| Success rate in situations 1 to 4 | 95% or more in each | 80% to 95% in any | under 80% in any |
| Median start latency | 1 second or less | 1 to 2 seconds | over 2 seconds |
| Clipping | The first word is always captured | The first word is sometimes lost | Often lost |
| Recordings lost in Part C | None | Lost only in force-quit or restart cases | Lost in a normal interruption |
| Part D | Everyone rants more than once and says it is as easy as their usual way or easier | Mixed | Most people say it is harder, or never use it |

The baseline matters here: if the Action Button on a chat app already starts capturing in about the same time, then speed is not an advantage and the case for rant rests on what happens after capture. That is still fine, but we should know.

## What to do with the result

- **Pass:** the Action Button is the first trigger (P-014). Move on to the other experiments.
- **Partial:** find which situations fail. A common fix is to make the Action Button open the app already recording, and use the Lock Screen control for the locked case. Rerun the failing rows.
- **Fail on locked-screen capture:** capture is two gestures from a locked phone (unlock, then press). Decide whether that is acceptable, or whether another trigger (Lock Screen control, a Shortcut, or the Watch) is the real first trigger. Update [decisions.md](../decisions.md).

## Results

Not run yet. Add a dated block here with the devices, iOS versions and the table of results.
