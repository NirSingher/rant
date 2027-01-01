# Tech risks

Status: proposed · Updated: 2027-01-01

Can we build it, and will it hold up. How to read these: [README.md](README.md#how-to-read-a-risk). Milestones: [../milestones.md](../milestones.md).

## T1 Capture

**Matters for:** both. For Nir it is the core of his use.

**Question:** Can one press start a recording from a locked iPhone, every time, and is the audio safe afterwards?

**Why it matters:** Capture that needs a second gesture breaks the first promise ([mission](../concept.md#mission)). iOS limits starting audio from a locked or background state, and developers report failures (audio session errors, Live Activity start errors). The engineering docs list this as the top risk.

**Experiments**
1. **Reliability by situation.** The [Action Button capture experiment](../experiments/action-button-capture.md) as written: 20 presses in each of the listed situations, on at least two devices and two iOS versions. About two days including the prototype.
2. **Interruption and kill test.** Start a recording, then interrupt it: a phone call, Siri, switching Bluetooth headphones, a timer alarm, low battery, force-quit, a reboot, Low Power Mode. 10 times each. Check what audio is on disk afterwards. The measure is seconds of audio lost, and the pass is that at most the last few seconds are ever lost and the app says so. About two days.
3. **A week in a pocket.** Nir uses only the prototype for every rant for 7 days, and logs each miss with what he was doing. This finds the failures a lab does not, such as a case or glove pressing the button, or the Action Button set to something else after an update. Compare with the fallbacks (Lock Screen control, Shortcut) used on the same days.

**Relevant if:** under 95% of locked-phone presses start a recording, or any interruption loses more than a few seconds, or the week log has more than 2 misses.
**Less relevant if:** 98% or more in all locked situations, no interruption loses audio, and the week has no misses.

**If it is real:** use the most reliable trigger as the main one and say so honestly in the app, add a "you are recording" confirmation (haptic and a sound), and write down which situations do not work. If no trigger is good enough, the promise changes, and that goes back to Nir.

## T2 Transcription on real rants

**Matters for:** both. Other people's voices and accents need others to test.

**Question:** Are the words right when the speaker is walking, upset, fast, or in a car, and does upload work on a bad connection?

**Why it matters:** Transcription is the base of everything. Public accuracy numbers come from clean read speech. Since audio is uploaded for transcription (P-027), the vendor choice, upload reliability and retention terms all matter. A wrong name becomes a wrong person in the directory.

**Experiments**
1. **Bake-off on real rants.** 10 to 15 of Nir's own recordings, 1 to 30 minutes, in realistic places. Run 2 to 3 cloud vendors and Apple's on-device engine. Hand-correct three 2-minute excerpts per recording and compare word error rate, using the setup from the [recording length trials](../experiments/recording-length-trials.md). About one week.
2. **Hostile audio and names.** A short set of difficult clips: wind, traffic, whispering, crying or laughing, fast speech, people's names and places, a few words in another language. Measure errors on **names and numbers only**, because those do the most damage downstream. Also check for invented text in long silences. About two days.
3. **Bad network and vendor terms.** Upload a 5, 30 and 60 minute file on good Wi-Fi, a weak connection, and with the connection dropped half way. Measure whether it resumes and how long it takes. In the same week, read each vendor's current terms for retention and training and write down what they say. Unverified claims stay marked as unverified ([engineering-docs](../../engineering-docs/README.md#evidence-quality)).

**Relevant if:** word error rate is over about 12% on real rants for every vendor, names are wrong in more than 1 in 10 mentions, an interrupted upload cannot resume, or no vendor offers zero retention and no training.
**Less relevant if:** two vendors are within a few points of each other under about 8%, names are right at least 9 times in 10, and uploads resume.

**If it is real:** pick the best vendor anyway, add a "who is this?" step so that the person confirms names once and rant remembers, and let the person correct the transcript. If no vendor has acceptable terms, the on-device mode moves up ([E-006](../../engineering-docs/decisions.md)).

## T3 The directory stays coherent

**Matters for:** both. Nir meets it first, after a few months.

**Question:** After 30, 60 or 100 notes, is the directory still one sensible picture, or a mess of duplicates and wrong merges?

**Why it matters:** The promise is a directory that is better after months. The risky step is merge: a topic merged wrongly cannot be recovered by a later step, and an over-cautious merge makes a pile of near-duplicate topics. This is the part of the product a chat assistant does not do.

**Experiments**
1. **Replay.** Feed notes one by one, in the order they were made, into the pipeline, and score the directory at 10, 30 and 60 notes: duplicate topics, wrong merges, missed merges, and people or stories split in two. Use Nir's real notes as they accumulate, plus a planted corpus (a persona with a known set of 12 topics and 8 people across 60 made-up notes) so the right answer is known. About one week for the setup, then it runs itself.
2. **Compare merge strategies.** On the same 60 notes, compare merging each note as it arrives, rebuilding the whole directory from all transcripts every time, and a mix (merge as it arrives, rebuild weekly). Record quality and cost. About three days.
3. **Faithfulness audit.** Pick 50 random directory items. For each, open the passage it cites and judge: does the passage really say that? Also run one of Nir's own notes through twice and count items that differ, to see how stable the output is. About one day.

**Relevant if:** wrong merges or duplicates exceed 15% of items at 30 notes, quality drops more than 10 points between 10 and 60 notes, or more than 5% of items cite a passage that does not say it.
**Less relevant if:** under 5% wrong at 60 notes with a flat curve, and 98% or more of items are supported by their passage.

**If it is real:** make the merge conservative and show uncertain links as suggestions the person confirms, keep the rebuild-from-transcripts path as a repair tool, and show fewer, surer items. Every directory item keeping its link to the transcript ([v1-scope](../v1-scope.md#leaving-room-for-the-process-side)) is what makes this recoverable.

## T4 Cost and background processing

**Matters for:** both. Background reliability is Nir's too. Cost against a price only matters for others.

**Question:** What does a heavy user cost per month, and does the queue actually finish when the person does not open the app?

**Why it matters:** iOS grants background time when it chooses, so "processed by the time I look" is not guaranteed. The doubtful-clip re-send (P-028) also needs the phone to be awake enough to cut and send a clip. Cost decides the price and whether a free tier is possible.

**Experiments**
1. **Cost model from real runs.** Log tokens, audio minutes and model calls for every trial recording. Project one 30-minute rant a day for a month and a light user at 5 minutes a day. Compare with a possible price of a few dollars a month. About one day once the trials exist.
2. **Seven days without opening the app.** Record every day, never open rant, plug in the phone at night. Log the time from stop to processed. Repeat with the phone not charging and with Low Power Mode. About a week, mostly waiting.
3. **The clip path.** Force the situation in P-028: a passage the analysis flags as doubtful. Measure how often it happens per 10 rants, how long the clip round trip takes when the phone is online and when it is not, and what the person sees while it waits. About two days.

**Relevant if:** a heavy user costs more than about half the likely price, median time to processed is over a day without opening the app, or the doubtful-clip path blocks more than 1 in 10 rants.
**Less relevant if:** cost is a small fraction of the price, the queue drains overnight on 6 of 7 nights, and clips are rare and quick.

**If it is real:** process shorter first (a quick summary now, the full pass later), batch at night, cap the length of a single rant, and send a gentle notification "your rants are ready" only when they are.
