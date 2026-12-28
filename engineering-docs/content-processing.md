# Content processing

Status: options, with the conclusion in [conclusions.md](conclusions.md) · Updated: 2026-12-27

After transcription, rant has a pile of messy monologue. Processing turns it into the directory: topics, needs, stories and so on that build up over time, with the context kept.

The hard part is not summarising one recording. ChatGPT and Claude already do that. The hard part is **merging each new recording into a growing body of context without losing the original words, and keeping the result useful a month later.**

## 1. Pipeline

Each stage writes its output and can be re-run independently. Raw transcripts are never overwritten. The recording stays on the phone and is kept until processing is done, then swept once it is more than 24 hours old ([E-014](decisions.md), [E-015](decisions.md), [E-022](decisions.md)), so a transcript can be redone only while the audio exists. Everything after the transcript can be re-run from the transcript at any time.

1. **Ingest.** Upload the audio to the transcription vendor, which keeps nothing ([E-019](decisions.md)). Keep the timestamped transcript, immutable, with the engine, model version and per-segment confidence. The audio stays on the phone until processing is done and it has been swept, and is never stored on our cloud.
2. **Clean (view only).** Remove fillers and fix obvious mis-hearings into a readable version. The raw transcript stays.
3. **Classify automatically.** Label the recording with one or more of the four types: vent, journal/memory/story, brainstorm, plan/decision. Nir's decision ([E-013](decisions.md)): detect the type automatically first, measure accuracy, then decide whether users must tag their own rants. Store the label with a confidence and where it came from (automatic or user). A recording can be mixed, and the user can correct the label, which also builds a labelled set for evaluation. If confidence is low, run a general extraction prompt instead of guessing. The type chooses the extraction prompt in the next step, which is why the types are grouped by "would the analysis be the same".
4. **Extract, and check.** Per type, produce structured items. Each item carries a pointer to the transcript span it came from. If something does not make sense (a garbled passage, an unsure name, a contradiction), flag the span and go back to the original recording to re-check just that passage ([E-022](decisions.md), [architecture.md](architecture.md#going-back-to-the-recording)). The patched transcript notes that it was re-checked.
   - Vent: emotions, triggers, the underlying need, people involved, what the user wished would happen.
   - Journal/memory/story: events, people, places, dates, feelings, a short narrative.
   - Brainstorm: ideas, connections between ideas, open questions, favourites.
   - Plan/decision: options, criteria, constraints, decisions made, next steps, what was dropped.
5. **Merge into the directory.** Match extracted items to existing topics, needs, people and stories. Create new ones where nothing matches. Update each entity's summary and add this recording to its timeline.
6. **Synthesise (on demand or on a schedule the user sets). Not in the first version.** The product docs leave this process side out of v1 (P-023). It will be the first "workflow" over stored artifacts, see [architecture.md](architecture.md#extension-point-workflows-over-rant-artifacts). Weekly digest, "what keeps coming up", a story arc, branches that look abandoned and could be pruned, a brief to take to a therapist.

Stages 1 to 5 run per recording. Stage 6 runs on a schedule or when the user asks. This is where the "feedback later" value is delivered, and it is the stage that most needs a strong model.

## 2. Where processing runs

### Option A: All on the device

Apple's Foundation Models framework gives apps a built-in model. Google's AICore and Gemini Nano is the Android equivalent. Open small models can also run through llama.cpp, MLX or ExecuTorch.

- Pros: private, free per use, works with no connection.
- Cons:
  - The context window is small. Apple's documentation tells developers to split long inputs into chunks, summarise each in a fresh session, and combine the summaries. At launch the window was about 4,000 tokens, so check `contextSize` on current devices (**unverified for 2026 devices**). A 30-minute rant is roughly 4,500 words, or about 6,000 tokens.
  - Small models are weak at the delicate parts: merging entities consistently over months, noticing a theme across ten recordings, and writing a gentle, accurate reflection.
  - Availability depends on the device (Apple Intelligence-capable hardware, supported Android models), which fragments the user base.
- Verdict: good enough for classification, titling and cheap clean-up. Not good enough alone for merge and synthesis.

### Option B: Cloud LLM, stateless calls

The app sends the transcript plus the relevant slice of the directory to a frontier model API and stores the structured result.

- Pros: best quality, one behaviour on iOS and Android, models improve without app updates, prompts can be changed server-side or app-side.
- Cons: transcript text leaves the device. Per-use cost (small: a 6,000-token transcript plus retrieved context is a few cents or less per recording on current API prices; **unverified**, compute from live prices before budgeting). Needs a connection, which is fine under the "deferred" reading.
- Privacy handling: explicit consent, a provider with zero-retention or no-training terms, send only what the step needs, and optionally strip names before sending and restore them after.

### Option C: Hybrid

On-device for cheap, private steps (transcription, classification, redaction of names, titling). Cloud LLM for extraction, merge and synthesis. Stages 1 to 3 never need the network, so a user with no connection still gets recordings, transcripts and labels, and the rest catches up later.

### Option D: User-supplied key or self-hosted

The user supplies their own model API key, or points the app at their own server. The repository is GPL-3.0, which fits this. This suits technical users and removes our cost and trust burden, but cannot be the default for a mainstream mobile app.

### Comparison

| | A. Device only | B. Cloud | C. Hybrid | D. Bring your own |
|---|---|---|---|---|
| Quality of merge and synthesis | Low | High | High | High |
| Privacy | Best | Weakest | Middle | User's choice |
| Cost to us | None | Per use | Per use, lower | None |
| Works with no connection | Fully | No | Partly | No |
| Same on iOS and Android | No | Yes | Mostly | Yes |
| Build effort | High (tuning small models) | Low | Medium | Low |

## 3. When processing runs (not in real time)

"Offline" means not in real time ([E-018](decisions.md)). Recording needs no connection. Transcription and processing both need one, so work waits in a queue until the phone is online.

- **One queue, two kinds of waiting item.** A recording waits as audio until the phone is online, then it is uploaded for transcription ([E-019](decisions.md)). Once its transcript is saved, processing (classify, extract, merge) calls the cloud model and waits for a connection if there is none. A rant queued offline can wait days. The sweep never removes a recording until its processing is done ([E-016](decisions.md), [E-022](decisions.md)), so audio stays on the phone until then, including when processing stalls.
- **No loss while waiting.** Queued items are stored in the local database and survive restarts. The user sees per-recording status: recorded, waiting for connection, transcribed, processed.
- **Retries.** Failed or interrupted calls retry with backoff when the connection returns.

- **After recording, if online and the phone is not stressed:** a short delay, then run stages 2 to 5. Best experience, because the result is ready when the user next opens the app.
- **Background tasks:** iOS `BGProcessingTask` and Android WorkManager can run work while charging or on Wi-Fi, but the OS decides when. iOS in particular gives no guarantee. Design for "usually done by morning", not "done in five minutes".
- **Catch-up on app open:** whatever is still pending runs when the user opens the app. Show clear per-recording status (recorded, transcribed, processed).
- **Notifications:** when a digest or reflection is ready, not for each step.
- Jobs must be idempotent and resumable, and record the model and prompt version so results can be redone later.

## 4. How the directory is stored

The directory is the product, so its format is a product decision as well as an engineering one.

### Option 1: Plain files (Markdown with front matter)

One file per topic, need, story or person, plus one per recording. Links between files. This is the "portable, you own it" story in its simplest form, and it opens in tools like Obsidian.

- Pros: real ownership, easy export, easy for the user to read and edit, easy to put in iCloud Drive or a synced folder.
- Cons: search and "find related" need an index. Concurrent edits (the user and the pipeline) can conflict. Mobile file sync is clumsy.

### Option 2: Database as the source of truth (SQLite)

Tables for recordings, segments, items, entities and links, with a vector index for similarity.

- Pros: fast queries, transactions, clean provenance links, works well on mobile.
- Cons: ownership and portability must be built as an export. User edits need a design.

### Option 3: Database plus Markdown view (recommended)

SQLite holds the immutable inputs, extraction results and an index. Markdown files are a **generated, user-editable layer**: each entity file has a machine-owned section (summary, timeline, links) and a user-owned section (notes). The pipeline rewrites only the machine-owned section. This keeps the ownership story, keeps queries fast, and avoids a conflict between the user's edits and the pipeline's.

### Merge quality: the part to test early

Matching "my manager keeps moving the deadline" to an existing topic is where value is won or lost. Plan for:

- Candidate retrieval with embeddings, then an LLM decision: same as an existing entity, a new one, or a split.
- A visible, correctable result. If the user can merge, split and rename entities, mistakes cost little and also give a free quality signal.
- A small, fixed set of entity kinds to start (topic, need, story, person) so the schema stays simple.
- An evaluation set built from real, anonymised or invented rants, run before and after every prompt or model change.

## 5. Open questions specific to processing

- How much of the original wording should the directory show by default? The mission says "keep the context", so likely every item links to its source quote.
- Is the output of a vent session something the user wants to read at all? Some vents may be best processed silently and only surface in a weekly view.
- Should the app ever respond during or right after a rant? The product answer so far is no, and this design agrees.
