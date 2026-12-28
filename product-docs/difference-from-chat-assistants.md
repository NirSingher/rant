# Difference from ChatGPT and Claude

Status: proposed positioning · Updated: 2026-12-26

Nir's question: why a dedicated app, rather than speaking to your own Claude or ChatGPT, and how does rant organize ramblings better?

Short answer: speaking into an assistant already works well for a single conversation. Rant is for the part that happens after, and across, many conversations, and for the person who does not want an answer in the moment.

## What the assistants already do well

Facts below were gathered by the positioning work on 2026-12-26 from news and vendor pages. Recheck them before using them outside the team.

- ChatGPT's Live Dictation [removed the 10-minute recording limit](https://gizmodo.com/chatgpts-new-live-dictation-feature-lets-you-rant-for-as-long-as-you-want-2000842516) in November 2026, so long rambling can be transcribed.
- ChatGPT's memory now [synthesizes across chats in the background](https://openai.com/index/chatgpt-memory-dreaming).
- Both assistants can summarize, extract action items and reflect on text you give them.

So voice capture plus a summary is not an edge. If rant only did this, the answer to "why a separate app" would be "no reason".

## Where a chat session falls short for this job

| Need | Chat assistant | Rant (proposed) |
|---|---|---|
| Speak without being answered | A voice chat responds as you talk. You can ask it to stay quiet, but it is not built for that. | Records first. Responds only when asked, later. |
| Build up over months | Each chat is a thread. Memory is opaque: you cannot see or fix what it kept. | A visible directory of topics, needs and stories that each rant is added to. |
| See what changed | You have to ask, and the assistant has to find the old chats. | Shows recurring items, contradictions and shifts without being asked. |
| Trace a claim back | A summary is not linked to the words it came from. | Every item links to a passage of the person's own transcript, and, for the first day, to the audio on their phone, separate from what the AI inferred. |
| Take it elsewhere | Locked into one product's memory. | Plain files the person owns, usable with any AI or writing tool. |
| Start in one gesture | Probably possible by pointing the Action Button at the assistant app (to be checked on a device), but you land in a conversation that waits for you. | One press records. Nothing waits for a reply. See [the capture experiment](experiments/action-button-capture.md). |

## The five differences

### 1. Speaking and feedback are separate moments
A voice chat answers as you talk. Rant records and gives feedback later, when the person asks. This is the strongest difference and the one assistants are least likely to copy, because it is the opposite of what they are built to do.

### 2. A directory, not a thread
The result is a visible, editable structure that grows with every rant. A transcript plus an opaque memory about the user is a different thing: you cannot browse it, correct it, or hand it to someone else.

### 3. Listen first
Assistants are tuned to respond and advise. Rant stays quiet unless invited.

### 4. Traceable
Every item links back to the person's own words, kept distinct from what the AI inferred. This is what makes it safe to build on: a plan or a book can be checked against what was really said.

### 5. Portable and private
Proposed (P-011, P-012), not yet confirmed by Nir:

- The directory is plain Markdown the person can export and delete at any time.
- Consumer ChatGPT [may train on dictation audio by default](https://gizmodo.com/chatgpts-new-live-dictation-feature-lets-you-rant-for-as-long-as-you-want-2000842516). Rant also sends audio to the cloud to be transcribed, so the difference is in the terms and not in where the audio goes: rant would have its vendor delete the audio straight after transcription, keep the original only on the phone, never keep audio on its cloud, and commit never to train on recordings or transcripts, and to send audio and transcripts to a cloud model only with consent.

Even with cloud processing, this is a real difference in terms. It is only a difference if we keep the promise, so Nir needs to confirm it before it goes into any product text.

## What an honest sceptic would say

- "I can paste all my transcripts into a long context and ask for connections." True, today, for a few dozen notes. The third experiment tests exactly this: [connecting-the-dots.md](experiments/connecting-the-dots.md) uses that as the baseline rant has to beat, not as a strawman.
- "ChatGPT will add a timeline." Possible. Time separation, trust and portability are harder to copy than organization.
- "People will not reopen the directory." The honest test of the idea is whether someone returns after a month.

## What would change our mind

If, in the experiments, a plain long-context prompt finds the same connections people rate as useful, and people never come back to a directory, then rant is a nicer recorder and the positioning above is wrong. We should know that before building more.
