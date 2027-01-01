# UX risks

Status: proposed · Updated: 2027-01-01

Can people use rant the way it is meant to be used. How to read these: [README.md](README.md#how-to-read-a-risk). Milestones: [../milestones.md](../milestones.md).

## U1 Capture habit

**Matters for:** both. Nir can run the diary alone, as a single case.

**Question:** When the urge to rant hits, does the person actually press the button, and can they end the rant without friction?

**Why it matters:** Capture that works in the lab does not help if people forget it exists, or hesitate, or lose the end of a rant because stopping is awkward. The time between the urge and the press is the window where the rant happens or does not.

**Experiments**
1. **Press diary.** 8 people who rant already use the capture prototype for two weeks. Log presses per day, the time of day, and a one-tap "what made you press" after each. Count days with zero presses. About two weeks, after the prototype exists.
2. **Time to first word.** With 5 people, time from "you feel like venting" to the first spoken word, for rant, Voice Memos and a chat app's voice mode, in three situations (on the sofa, walking, driving with the phone in a mount). About an afternoon.
3. **How to stop.** Test three endings on the same people: tap to stop, stop after a long silence, and a long press. Measure lost endings (the last sentence missing), cut-offs in the middle of a pause, and which people prefer. About one week alongside the press diary.

**Relevant if:** fewer than half of the people press it on 3 or more days a week by week 2, time to first word is not clearly shorter than Voice Memos, or more than 1 in 10 rants is cut off or lacks its ending.
**Less relevant if:** most people press daily by week 2 and stopping is not mentioned as a problem.

**If it is real:** change the trigger, add a gentle reminder at the person's own chosen time (not a streak), and set the silence rule by the result.

## U2 Speaking with no reply

**Matters for:** both, but Nir's answer is one answer. Experiments 1 and 3 need other people to say whether it holds for most.

**Question:** Is it satisfying to talk and hear nothing back, or do people feel the need for a response in the moment?

**Why it matters:** The core insight is that the time you want to rant is not the time you want feedback ([concept](../concept.md#the-core-insight)). If most people actually want an acknowledgement, the product's main difference is wrong, and the choice of no live feedback (P-008) would need to change.

**Experiments**
1. **Three endings, one week each.** 10 people, each trying all three in turn, in random order: (a) nothing after the rant, just "saved"; (b) a short acknowledgement of what was heard ("got it, 3 topics, one about work"); (c) a digest the next morning. After each rant, one tap: "How did that feel?" (relieved, neutral, unfinished). Compare. About three weeks. This is a fake-it test: the acknowledgement and digest can be written by hand.
2. **When do people ask.** Log when people press the ask-for-perspective button (Flow 6) in M3: the same hour, the same day, a week later, or never. Follow with a short interview about why.
3. **The gap interview.** At the end of week 1, ask: "Think of the last rant. When did you want a response, and from whom? What did you do with the wish?" Code the answers: none, wanted right then, wanted later, wanted from a person. About 30 minutes each with 10 people.

**Relevant if:** more than a third rate "unfinished" after no reply and prefer the acknowledgement, or few ever ask for perspective at all (which also means the second half of the product is not wanted).
**Less relevant if:** most rate "relieved" or "neutral" with no reply, and asking happens later, not in the same hour.

**If it is real:** add a tiny acknowledgement (not advice) as the last thing on screen. If it is mostly "from a person", that supports the [therapist use case](../concept.md#rant-types) and the process side (P-023).

## U3 The directory is understandable and not a chore

**Matters for:** mostly others. Nir knows how it works, so first-time understanding needs fresh eyes. The correction count matters for both.

**Question:** Within a minute of opening the directory, does the person know what they are looking at, and how much do they have to fix?

**Why it matters:** The product is the directory (P-009). If it reads like a wall of generated text, or needs constant correction, it becomes homework and people stop.

**Experiments**
1. **Think-aloud on their own rants.** Five people each record 5 rants, then see the directory built from them and speak their thoughts aloud. Measure: time until they can say what rant did, and the first thing they tap. Look for moments of confusion. About one day per person.
2. **Correction count.** In M2 and M3, log every rename, merge, move and delete, per 10 rants. Also ask the person to read five items and mark "true", "off", "wrong". The number that matters is corrections per rant, and whether it goes down after the first week or stays flat.
3. **Two layouts, same data.** Show the same directory as (a) topics, needs and stories, and (b) a timeline with people and themes. Ask the same five questions ("what came up most?", "find what I said about X", "what changed?") and time them. About two days.

**Relevant if:** fewer than 3 of 5 can explain what rant did within a minute, more than about two corrections a rant persist after week 1, or layout (b) wins the tasks.
**Less relevant if:** 4 of 5 explain it unaided, corrections fall to under one a rant after a week, and (a) wins or ties.

**If it is real:** change the presentation before touching the analysis: lead with a few items and a "see more", show the person's own words first and the label second, and apply corrections automatically to future rants so that one fix is enough.

## U4 The four types fit how people rant

**Matters for:** both. Experiments 1 and 3 can be run on Nir's own rants. Experiment 2 needs others.

**Question:** Do the four types (vent, journal and memory, brainstorm, plan and decide) match what people say, and is a wrong type noticed and annoying?

**Why it matters:** Rant detects the type automatically (P-017), and a wrong type uses the wrong extraction. Real rants mix types. If the set is wrong, everything downstream is wrong in a way that looks plausible.

**Experiments**
1. **Classification accuracy.** The [rant-type classification experiment](../experiments/rant-type-classification.md) as written, on the recordings from the length trials.
2. **Free sort.** Give 5 people 15 of their own rants, ask them to group them by "what I was doing" in their own words, with no categories given. Compare their groups with our four. If their groups do not map, the set is wrong. About one hour each.
3. **What a wrong type feels like.** Run 10 of someone's rants through the wrong type on purpose, and ask them to rate the result next to the correct one. Learn how much a misclassification actually costs, so the accuracy bar reflects the harm and not a round number. About one day.

**Relevant if:** accuracy is under the bar in the classification doc, more than a third of rants are judged "mixed" by the person, or free sorts need a fifth category repeatedly.
**Less relevant if:** accuracy passes, mixed rants are treated gracefully (labelled with two types), and free sorts fit the four.

**If it is real:** allow a primary and a secondary type, ask the person only when confidence is low, or change the set. The set is marked open to change already (P-010).
