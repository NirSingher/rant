# rant

Rant is a place to think out loud, whenever and wherever you are. You speak, and rant gives what you say a shape you can come back to. It catches the tidbits, turns abstract thoughts into clear, concrete ones, and connects the dots when you need them. What builds up is a directory of topics, needs and stories that is yours to keep.

This repository holds the docs first and the code later. It is licensed under GPL-3.0.

## Use cases

Rant has four kinds of rant, grouped by whether the analysis would be the same. Each one is a use case. The examples are illustrative, taken from how Nir described the product, and the set is a starting point. Rant detects the type itself. Full detail is in [product-docs/concept.md](product-docs/concept.md#rant-types).

| Use case | What the person does | What rant builds from it |
|---|---|---|
| **Vent** | Lets out what weighs on them. This includes preparing for a therapy session, or working on perspective and emotions. | Emotions, triggers and recurring themes over time, and how perspective shifts. |
| **Journal, memory and story** | Recounts the day, a period of their life, or a memory. | A dated timeline linking days, people and places. The base for a story arc, or a book. |
| **Brainstorm** | Throws out ideas without filtering: a project, a post for a blog, a product. | Ideas clustered by theme, open questions and the promising directions. |
| **Plan and decide** | Thinks through a strategy or a choice, talking it over time. | Options, trade-offs and commitments, and the paths to prune when there are too many. |

What these share is that the time you want to rant is not the time you want feedback. Rant records first and gives perspective later, when asked. Later, a second side can use what rant has built, on the days the person wants to process everything they said and reach conclusions and action items. See [product-docs/concept.md](product-docs/concept.md#two-sides-rant-now-process-later).

| Folder | What is in it |
|---|---|
| [product-docs](product-docs/README.md) | Vision, mission, concept, how rant differs from general chat assistants, user flows, specs and product decisions |
| [engineering-docs](engineering-docs/README.md) | Options and conclusions for recording, transcription and processing; the architecture plan; engineering decisions |

Both folders follow the same layout: a `README.md` index, a `decisions.md` log, and kebab-case file names with a status line at the top of each doc.
