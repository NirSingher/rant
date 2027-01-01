# Risks

Status: proposed · Updated: 2027-01-01

What could make rant not work well, grouped into three kinds: **tech** (can we build it), **UX** (can people use it the way it is meant), and **value** (would they want it, and keep wanting it). Each risk has one question, about three experiments that would show whether it is real, and what result would make us worry or relax.

Nir said the app will probably be built anyway, because he needs it. So these risks are read as **what to fix and what to learn**, not as reasons to stop. The exception is the value risks about other people, which decide whether rant becomes a product or stays personal ([the two questions](../milestones.md#two-questions-not-one)). The milestones they belong to are in [../milestones.md](../milestones.md). The four early experiments that already exist are in [../experiments/](../experiments/README.md) and are reused here, not repeated.

| Kind | Doc | Risks |
|---|---|---|
| Tech | [tech.md](tech.md) | T1 capture, T2 transcription, T3 directory coherence, T4 cost and background processing |
| UX | [ux.md](ux.md) | U1 capture habit, U2 speaking with no reply, U3 the directory is understandable, U4 the four types |
| Value | [value.md](value.md) | V1 connections worth having, V2 people come back, V3 trust, V4 beats a chat assistant |

## How to read a risk

Each risk has the same parts.

- **The question** to answer, in the words Nir would ask it.
- **Why it matters**, and what breaks if the answer is bad.
- **Three experiments**, ordered cheapest first. Each says what to do, with how many people or recordings, and roughly how long.
- **Relevant if / Less relevant if.** The result that says the risk is real, and the result that says it is smaller than we feared. Everything in between means run a bigger version before deciding.
- **If it is real:** what we would change.

All numbers are proposals. Nir should change them before an experiment runs, not after.

## Who each risk matters to

Two audiences, two questions. **Nir alone** is a forgiving, informed user of his own tool, who can test with his own rants and needs no one else. **Others** are people who have not read these docs and have to want it. A risk can matter to both, in different ways.

| Risk | Matters for Nir alone | Matters only for others | Can Nir test it by himself? |
|---|---|---|---|
| T1 Capture | Yes, it is the core of his use | Other phones, cases and habits | Yes |
| T2 Transcription | Yes, wrong names in his own directory | Accents and other voices | Mostly; others' voices need others |
| T3 Directory coherence | Yes, after a few months of his own use | Not specific | Yes, by replaying his notes |
| T4 Cost and background processing | Background: yes. Cost: a personal budget | Cost against a price | Yes |
| U1 Capture habit | Yes, does he keep pressing it | Whether strangers discover and keep the habit | Partly; a diary of one |
| U2 Speaking with no reply | He can tell in a week | Whether it holds for most people | Partly; one person is one answer |
| U3 Directory understandable | He knows how it works, so he is a poor judge of this | Yes, first-time understanding | No, needs fresh eyes |
| U4 The four types | Yes, does it sort his rants well | Whether the set fits others | Mostly |
| V1 Connections worth having | Yes, it is his reason to build it | Whether the same holds for others | Yes, on his own notes |
| V2 People come back | Yes, does he still use it in month 3 | Retention and demand | Only his own part |
| V3 Trust | Low. Nir accepted cloud processing | Yes, strangers may hold back | No |
| V4 Beats a chat assistant | Yes, it is his own first question | Whether others pay for the difference | Yes, the comparison; not the price |

The ones that need others are where the M3 cohort earns its cost: U3, V3, the retention and payment parts of V2 and V4, and whether U2 holds for most people.

## Ranking

Two orders. The first is for making the app good for Nir, and is what M0 to M2 follow. The second is for deciding how far to take it, and is what M3 and M4 follow.

| Risk | What it changes if bad | Cheap to test now | Milestone | Order for Nir | Order for others |
|---|---|---|---|---|---|
| T1 Capture | The trigger, or the one-press promise | Yes, about two days | M0, M1 | 1 | 2 |
| V1 Connections worth having | What the directory does, or how it is positioned | Yes, with pasted transcripts | M0, M2, M3 | 2 | 1 |
| T2 Transcription | The vendor, and a names step | Yes | M0 | 3 | 7 |
| T3 Directory coherence | How merges work | Yes, by replaying notes | M0, M2 | 4 | 5 |
| U1 Capture habit | The trigger, reminders, how a rant ends | Partly | M1, M3 | 5 | 6 |
| V2 People come back | Whether it becomes a product | Own part now; the rest in M3 | M0, M3 | 6 | 3 |
| V4 Beats a chat assistant | What to build, and what to say | Yes, with friends and a prompt | M0, M3 | 7 | 4 |
| U4 The four types | Tagging, or the set | Yes | M2 | 8 | 10 |
| U2 Speaking with no reply | Whether an acknowledgement is added | Yes, Wizard of Oz | M3 | 9 | 8 |
| T4 Cost and background processing | Speed, batching, price | Yes | M1 | 10 | 9 |
| U3 Directory is understandable | Design | Yes, five people | M2 | 11 | 11 |
| V3 Trust | Whether on-device moves earlier | Partly | M1, M3 | 12 | 5 |

The order is a first guess and changes as results arrive.

## Reading the results

Some results mean more than a single risk. These patterns point to what to do next.

| Pattern | What it means | What to do |
|---|---|---|
| Good connections (V1 passes), nobody returns (V2 fails) | The analysis works, the habit does not. If Nir himself returns, it may be a tool for people like him and not for everyone | Test ways to bring people back (perspective on request, a weekly look) before building more analysis |
| People return but connections are ordinary (V1 weak, V2 strong) | The value is the act of speaking and a place to keep it, not the analysis | Narrow to capture plus a simple record, and stop claiming what the analysis cannot do |
| Everything passes but V4 fails | People, Nir included, get the same from their assistant | The difference has to be something a chat cannot do. Look again at time separation and the kept, growing directory. If nothing remains, rant stays a personal tool that needs no launch |
| Good for Nir, trust (V3) fails for others | Strangers hold back, so the real material never arrives | Move the on-device mode earlier before any launch. Nir's own use is unaffected |
| Capture (T1) fails | The promise of one press is not available on iOS in the form we want | Use the best fallback trigger, or change the promise. Decide before building anything else. The app still gets built |

## Adding a risk

Add it to the right file with the same parts, a row to the ranking table above, and a line in [../index.md](../index.md) if people will look for it by topic.
