# Early experiments

Status: proposed · Updated: 2026-12-26

Four small tests to run before the app is built out. Each one tries to settle a question that would otherwise be a guess. They are experiments, not features: the point is to learn something, and a failed experiment is a useful result.

| Experiment | The question | Why it comes early |
|---|---|---|
| [Action Button capture](action-button-capture.md) | Can one press start a reliable recording from anywhere on an iPhone? | If capture is not effortless, nothing else matters. iOS has limits on starting recording from a locked or background state. |
| [Recording length trials](recording-length-trials.md) | How do transcription and processing hold up from one minute to an hour? | Rants are long and rambling. The answer sets maximum length, chunking, cost and wait time. |
| [Rant-type classification](rant-type-classification.md) | Does rant detect a rant's type accurately enough that the person does not need to tag it? | Nir decided on automatic detection and will decide on tagging from the result. It also reuses the recordings from the length trials. |
| [Connecting the dots](connecting-the-dots.md) | Does rant find real, useful connections between separate voice notes, better than pasting them into a chat? | This is the product's central bet. If it fails, the positioning in [difference-from-chat-assistants.md](../difference-from-chat-assistants.md) is wrong. |

## Suggested order

1. **Action Button capture** first, since it needs only a tiny prototype and tells us if the primary trigger works.
2. **Recording length trials** next, since it needs recordings and a basic pipeline and feeds the engineering decisions on transcription.
3. **Rant-type classification** alongside the length trials, on the same recordings, and again on real rants as they accumulate.
4. **Connecting the dots** last, since it needs a few weeks of real notes and the pipeline from the second experiment. Start collecting the notes during the first two: begin recording real rants now with any recorder and keep them.

The third experiment's collection phase can run alongside the other two. It has the longest wait.

## How the experiments are judged

Every experiment doc has the same parts: what it tries, setup, how to run it, what is measured, what counts as success, and a Results section that stays empty until it is run.

**All thresholds are proposals.** They are starting points picked to be demanding but reachable, not numbers anyone has agreed. Nir should change them before running if they look wrong. Each doc says what to do at three outcomes:

- **Pass:** build on it as planned.
- **Partial:** the result is mixed. The doc names what to change and what to rerun.
- **Fail:** the doc names what the failure means for the plan.

## Shared rules

- **Use real material where possible.** Scripted or synthetic recordings are useful to plant known facts, but real rants are what matter. Where real rants contain private content, run the trials on the person's own device and data and share only scores.
- **Record what was run.** Date, device and OS version, app build, engine and model versions, and prompt versions. Results are only comparable if these are known.
- **Compare to a baseline.** Each experiment names the thing rant has to beat or match, such as an Action Button mapped to a chat app.
- **Write results in the doc.** Add a dated block at the bottom of the experiment doc and a line in [decisions.md](../decisions.md) if it changes a decision.
- **Keep a small log of surprises,** because those matter most.

## Relation to the engineering evaluation

[engineering-docs/conclusions.md](../../engineering-docs/conclusions.md) proposes a small evaluation of transcription engines and a prototype of one-gesture capture. The first two experiments here, and the classification one, are the product-side version of the same work and should share their recordings and prototype, so that nothing is collected twice.

## Beyond these four

The wider set of risks and experiments, including UX and value tests that need real users, is in [risks/README.md](../risks/README.md), and the order of work is in [milestones.md](../milestones.md).
