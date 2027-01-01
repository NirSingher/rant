# Product docs

**Start here:** [concept.md](concept.md) for what rant is, then [decisions.md](decisions.md) for what is settled and what is only proposed. To find something by topic, use [index.md](index.md).

Product vision, mission, specs, user flows, experiments and decisions for rant. Engineering choices (transcription, processing, storage, accounts and sync) live in [engineering-docs](../engineering-docs/README.md) and use the same layout.

| Doc | Question it answers | Status | Updated |
|---|---|---|---|
| [index.md](index.md) | Where do I find something by topic? | Living index | 2026-12-27 |
| [decisions.md](decisions.md) | What has Nir decided, what is only proposed, and what is still open? | Living log | 2026-12-26 |
| [concept.md](concept.md) | What is rant, who is it for, what is its mission and value? | Confirmed core, proposals marked | 2026-12-26 |
| [difference-from-chat-assistants.md](difference-from-chat-assistants.md) | Why a dedicated app and not ChatGPT or Claude with voice? | Proposed positioning | 2026-12-26 |
| [v1-scope.md](v1-scope.md) | What is in the first version and what is deliberately left out? | Proposed | 2026-12-26 |
| [user-flows.md](user-flows.md) | What does a person do, step by step, from first launch to getting value? | Proposed | 2026-12-26 |
| [experiments/README.md](experiments/README.md) | Which early tests should we run, how, and what counts as success? | Proposed | 2026-12-26 |
| [experiments/action-button-capture.md](experiments/action-button-capture.md) | Can one press start a reliable recording from anywhere on an iPhone? | Proposed | 2026-12-26 |
| [experiments/recording-length-trials.md](experiments/recording-length-trials.md) | How do transcription and processing hold up as recordings get longer? | Proposed | 2026-12-26 |
| [experiments/rant-type-classification.md](experiments/rant-type-classification.md) | Does rant detect a rant's type accurately enough that the person never has to tag it? | Proposed | 2026-12-26 |
| [experiments/connecting-the-dots.md](experiments/connecting-the-dots.md) | Does rant find real, useful connections between separate voice notes? | Proposed | 2026-12-26 |
| [milestones.md](milestones.md) | What are the steps from here to knowing how far rant should go and for whom, and what gate ends each? | Proposed | 2027-01-01 |
| [risks/README.md](risks/README.md) | What could make rant not work well, for Nir or for others, and how do we find out? | Proposed | 2027-01-01 |
| [risks/tech.md](risks/tech.md) | Can we build it: capture, transcription, directory coherence, cost? | Proposed | 2027-01-01 |
| [risks/ux.md](risks/ux.md) | Can people use it as intended: habit, no reply, the directory, the four types? | Proposed | 2027-01-01 |
| [risks/value.md](risks/value.md) | Would people want it and keep it: connections, return, trust, versus a chat assistant? | Proposed | 2027-01-01 |

## Find by topic

Looking for something by subject and not by file name? Use [index.md](index.md).

## Conventions

- Every doc opens with its title, then one line: `Status: ... · Updated: YYYY-MM-DD`.
- Status words: **confirmed** (Nir decided it), **proposed** (our suggestion, Nir has not decided), **open** (a question with no answer yet). Anything not marked confirmed is a proposal, including every numeric threshold in the experiments.
- File names are kebab-case with no numbers, so they can be renamed or reordered without breaking links.
- Decision IDs are `P-001`, `P-002`, and so on, and are never reused. Engineering decisions use `E-001`.

## How to add a doc

1. Create the file in this folder with the title and status line.
2. Add a row to the table above, with the question the doc answers in the person's own words.
3. If the doc settles something, add a row to [decisions.md](decisions.md) that links back to the doc.
4. Add a line to [index.md](index.md) if people will look for it by topic.
