# Risks

Status: proposed · Updated: 2027-01-01

What could make rant not work, grouped into three kinds: **tech** (can we build it), **UX** (can people use it the way it is meant), and **value** (would they want it, and keep wanting it). Each risk has one question, about three experiments that would show whether it is real, and what result would make us worry or relax.

The milestones they belong to are in [../milestones.md](../milestones.md). The four early experiments that already exist are in [../experiments/](../experiments/README.md) and are reused here, not repeated.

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

## Ranking

How much each risk could hurt, and how soon it can be tested. Risks at the top decide whether there is a product, and come first.

| Risk | Hurts if true | Cheap to test now | Milestone | Order |
|---|---|---|---|---|
| V1 Connections worth having | Kills the central bet | Yes, with pasted transcripts | M0, M2, M3 | 1 |
| T1 Capture | Kills the one-press promise | Yes, about two days | M0, M1 | 2 |
| V2 People come back | Kills the business | Partly (smoke test), fully only in M3 | M0, M3 | 3 |
| V4 Beats a chat assistant | Kills the reason to exist | Yes, with friends and a prompt | M0, M3 | 4 |
| T3 Directory coherence | Breaks the promise as it grows | Yes, by replaying notes | M0, M2 | 5 |
| V3 Trust | Makes people hold back, which starves everything | Partly | M1, M3 | 6 |
| T2 Transcription | Hurts quality, fixable by changing vendor | Yes | M0 | 7 |
| U2 Speaking with no reply | Could undercut the core insight | Yes, with Wizard of Oz | M3 | 8 |
| U1 Capture habit | Low use even if capture works | Partly | M1, M3 | 9 |
| U3 Directory is understandable | Fixable with design | Yes, five people | M2 | 10 |
| U4 The four types | Fixable by tagging or changing the set | Yes | M2 | 11 |
| T4 Cost and background | Hurts pricing and speed, not the idea | Yes | M1 | 12 |

The order is a first guess. It changes as results arrive.

## Reading the results

Some results mean more than a single risk. These patterns point to what to do next.

| Pattern | What it means | What to do |
|---|---|---|
| Good connections (V1 passes), nobody returns (V2 fails) | The analysis works, the habit does not | Test ways to bring people back (perspective on request, a weekly look) before building more analysis |
| People return but connections are ordinary (V1 weak, V2 strong) | The value is the act of speaking and a place to keep it, not the analysis | Narrow to capture plus a simple record, and stop claiming what the analysis cannot do |
| Everything passes but V4 fails | Users get the same from their assistant | The difference has to be something a chat cannot do. Look again at time separation and the kept, growing directory |
| Good in the lab, trust (V3) fails | People hold back, so the real material never arrives | Move the on-device mode earlier |
| Capture (T1) fails | The promise of one press is not available on iOS in the form we want | Use the best fallback trigger, or change the promise. Decide before building anything else |

## Adding a risk

Add it to the right file with the same parts, a row to the ranking table above, and a line in [../index.md](../index.md) if people will look for it by topic.
