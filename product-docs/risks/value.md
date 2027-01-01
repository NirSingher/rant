# Value risks

Status: proposed · Updated: 2027-01-01

Would people want rant, and keep wanting it. How to read these: [README.md](README.md#how-to-read-a-risk). Milestones: [../milestones.md](../milestones.md).

## V1 Connections worth having

**Matters for:** both. Experiments 1 and 3 can run on Nir alone. The weekly letter needs others, and shows whether it holds beyond Nir.

**Question:** Does rant show the person something true about their own rants that they had not seen, and that is worth knowing?

**Why it matters:** This is the central bet. If a pile of transcripts or a chat's memory does as well, the positioning in [difference-from-chat-assistants.md](../difference-from-chat-assistants.md) is wrong.

**Experiments**
1. **Planted connections.** [Connecting the dots, Phase A](../experiments/connecting-the-dots.md): about 20 notes, a written key of 8 to 12 real connections, rant against a long-context chat baseline, rated blind. About two weeks including the notes.
2. **The weekly letter.** Before any app, 5 people record rants for 4 weeks, and once a week each gets a hand-checked list of the threads rant found (using the pipeline, edited by Nir if it is wrong). Each person rates each item: new and right, right but obvious, wrong, useless. About four weeks, with little building.
3. **The month-later test.** For each of 5 people, pick a topic from the first week and ask in week 4: "What have you said about this so far?" They answer from memory first. Then show rant's version. Rate: was rant's version more complete, and did it include something they had forgotten? About one hour each.

**Relevant if:** fewer than 1 in 10 shown connections is "new and right", more than 25% are wrong, or the baseline is clearly preferred.
**Less relevant if:** at least 1 in 4 is "new and right", 10% or fewer wrong, and rant wins or ties blind while also keeping and growing the result.

**If it is real:** see [what to do with the result](../experiments/connecting-the-dots.md#what-to-do-with-the-result).

## V2 People come back

**Matters for:** Nir's own return matters to him, and the rest only matters for the product. Experiment 2 includes Nir, and experiments 1 and 3 need others.

**Question:** Do people rant again the next week, and do they open the directory without being asked?

**Why it matters:** A product that is a good idea on day one and forgotten by day ten is not a product. A directory that is never reopened is a technical success and a product failure ([the decisive measure](../experiments/connecting-the-dots.md#what-counts-as-success)).

**Experiments**
1. **Landing page.** A one-page site with the tagline ("Rant away, rant will pick up the threads."), a demo of what the directory looks like, and a sign-up. Run it with three different framings (vent, brainstorm, journal) to small audiences. Measure sign-ups and which framing pulls. Then interview the first 10 sign-ups. About one week. This tests demand and which use case to lead with, not whether they will stay.
2. **Four-week usage.** M3's cohort of about 10 people. Log rants per week, directory opens without a prompt, and how many were recording in week 4. Pass thresholds are in [milestones](../milestones.md#m3-real-use-by-a-few-people).
3. **The "disappointed" question.** At week 4, ask the standard question: "How would you feel if you could no longer use rant?" (very disappointed, somewhat, not). Follow up with "what would you use instead?" and "who would you recommend it to?". About 15 minutes each.

**Relevant if:** fewer than half are still recording in week 4, median directory opens are under one in 3 weeks, or under 40% would be very disappointed.
**Less relevant if:** most are recording in week 4, they open the directory on their own, and 40% or more would be very disappointed.

**If it is real:** test what brings people back (perspective on request, a weekly look), narrow to the use case that did stick, or conclude that the need is not frequent enough.

## V3 People trust it with the real stuff

**Matters for:** others only, for the most part. Nir has accepted cloud processing (P-005, P-027). Run it in M3 and not before.

**Question:** Will people say the things that matter when they know the audio is uploaded for transcription, and the transcript goes to a cloud model?

**Why it matters:** People vent things they would not put in a note. If they hold back, the directory is built from the safe parts and is quietly worth less. Audio upload was a deliberate choice for accuracy (P-027), so this is its price.

**Experiments**
1. **Consent wording test.** Show 10 people three versions of the consent screen. Ask them to explain in their own words what happens to their voice and their words, and what they would do next (accept, decline, ask a question). Comprehension is the measure. About one day.
2. **Candor comparison.** Ask 8 people to rate, after each rant in M3, "How much did I hold back?" (1 to 5). Compare with the same question for their ordinary voice memos or notes. Also ask at the end: "Is there something you would have said if this stayed on the phone?". About four weeks alongside M3.
3. **On-device mode test.** Tell half of a small group the truth (upload, then delete) and the other half the same plus the plan for a later on-device mode (P-005). Compare hold-back scores and sign-up. This tells us what an on-device mode is worth before building it. About two weeks.

**Relevant if:** fewer than 7 in 10 can explain the data path correctly, the typical hold-back score is 3 or more, or more than a quarter say they would say more if it stayed on the phone.
**Less relevant if:** most understand it, hold-back is under 2, and few say they would say more.

**If it is real:** move the on-device mode earlier, shorten what is said up front to one honest line, show a visible "deleted from the vendor" confirmation, and never overstate. P-027 means the wording must not say audio is never sent ([decisions.md](../decisions.md)).

## V4 A dedicated app beats a chat assistant with a good prompt

**Matters for:** both. Nir can run experiment 1 on himself, which answers his own first question. Experiment 3 on price needs others.

**Question:** Is rant better than ChatGPT or Claude with voice and a well-written prompt, for someone who wants what rant promises?

**Why it matters:** This is Nir's first question about the project. Voice capture and a summary are not a moat (live dictation in chat apps has removed the length limit, and memory features synthesise across chats). If a friend can get 80% of the value by pasting rants into a chat and saying "keep a running list", a separate app has to earn its place.

**Experiments**
1. **Prompt workflow against rant.** 6 people for two weeks use a prepared prompt and their own assistant to rant by voice and keep a running list of topics, needs and stories. Then two weeks with rant. Ask which they would keep, and why. Record what they missed from either. About four weeks.
2. **Feature ablation.** Give one group only the transcripts and summaries, and another the directory with provenance and connections. Compare directory opens and the week-4 "disappointed" answer. This shows which feature carries the value, and whether the difference is the analysis, the record, or the separation of time. About four weeks alongside M3.
3. **Would they pay.** At week 4, ask price questions (too cheap, a bargain, getting expensive, too expensive) and whether they would pay for rant if they could get their chat assistant free. About 15 minutes each, with 15 to 20 people including M3.

**Relevant if:** most testers prefer the chat workflow, the ablation shows no difference between the groups, or almost no one would pay when the chat assistant is free.
**Less relevant if:** most keep rant, the directory group returns clearly more, and a majority name a price above what the product costs to run.

**If it is real:** lean on what a chat cannot do and the ablation shows matters (the separation of time, the kept and growing directory, the record the person owns), and drop what it can. If nothing remains, the answer to Nir's question is that there is no separate app, and the honest result is to say so.
