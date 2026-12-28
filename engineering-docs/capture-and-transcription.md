# Capture and transcription

Status: options, with the iPhone-first conclusion in [conclusions.md](conclusions.md) · Updated: 2026-12-27

Scope update: the first version is iPhone only and English only ([E-003, E-004](decisions.md)), and transcription is done in the cloud ([E-019](decisions.md)). The Android and multi-language material below is kept for later phases.

Two problems: getting audio recorded reliably with almost no friction, and turning it into text.

## 1. Capture

Nothing downstream matters if a rant is lost or the app is slow to start recording.

### Principles

- **Audio stays on the phone and is never stored on our cloud.** Nir's decision of 2026-12-27 ([E-014](decisions.md)), which replaces the earlier choice to delete audio after transcription ([E-012](decisions.md)). The recording is kept locally until its processing is done, and a daily sweep then removes recordings more than 24 hours old ([E-015](decisions.md), [E-022](decisions.md)). It is never stored on or synced through our servers. It is uploaded to a transcription vendor only for the transcription call ([E-019](decisions.md)). The user's own iCloud device backup may include it, which Nir confirmed is fine because that is the user's cloud, not ours. Transcripts and derived artifacts are kept as well. Within the 24-hour window a transcript can be redone with a better engine, and if transcription fails the audio is still there to retry. After the sweep only the transcript remains, so extracted items link to transcript spans. The sweep never removes a recording whose processing is not done ([E-016](decisions.md), amended by [E-022](decisions.md)): it keeps the recording, retries, and warns the user. The analysis can also go back to the original recording to re-check a doubtful passage. We propose that the user can also delete a recording earlier.
- **Write to disk continuously.** Record in short segments (for example 30 to 60 seconds) in a compressed format (AAC/m4a, or Opus). A crash, a phone call or a killed process then loses seconds, not the rant.
- **Do nothing heavy while recording.** No live transcription or LLM calls during capture. This keeps battery and thermal cost low and follows the "not interactive" decision.

### iOS

- Entry points: Action Button, Lock Screen control, Shortcuts, Siri, a home-screen widget, and a Watch complication later.
- The App Intents `AudioRecordingIntent` protocol is the intended route for starting a recording from the system. Apple's documentation says the app must start a Live Activity when recording begins and keep it alive while recording, or the system stops the recording.
- Developer forum threads from this year report failures when starting a recording from the Lock Screen or the background (for example `AVAudioSession.setActive()` failing with OSStatus 561015905, and Live Activity start failing with "Target is not foreground"). These are questions without published answers.
- **Implication:** the fastest path, "press the Action Button with the phone locked and speak", is the riskiest to get right. It needs a prototype on real devices early. The fallback is that the shortcut opens the app, which starts recording immediately, and that is still only one tap.

### Android

- Entry points: Quick Settings tile, home-screen widget, app shortcut, a power-button or assistant gesture where the vendor allows it, and Wear OS later.
- Recording must run in a foreground service of type `microphone` with a visible notification.
- Android 14 and later restrict starting microphone foreground services from the background. A tile tap is a user interaction, so it probably qualifies, but this is **unverified** and needs a prototype.
- Battery optimisation behaviour varies by vendor, which makes long recordings more fragile than on iOS.

### Format and size

Speech at 24 to 32 kbps mono AAC or Opus is about 11 to 15 MB per hour, so storage is not a concern with a 24-hour sweep: a heavy user at 30 minutes a day holds under 10 MB. Transcription models want 16 kHz mono, so conversion happens in the transcription step.

## 2. Transcription

**Decision (Nir, 2026-12-28, [E-019](decisions.md)): transcription is done in the cloud.** The audio is uploaded for the call and not stored by rant. Option E is therefore the first-version path, and options A to D are the basis of the later on-device mode. The vendor is chosen by the evaluation in [conclusions.md](conclusions.md#next-step-a-small-evaluation-before-building).

### What we need from a transcriber

| Need | Why |
|---|---|
| Long-form without a cap | Rants run from one minute to an hour. |
| Word or segment timestamps | Provenance: every extracted point links back to the moment it was said. |
| Good on messy speech | Hesitations, restarts, emotional speech, background noise. |
| Multiple languages | Not decided, but Nir's examples suggest at least English. Treat Hebrew and mixed-language support as an open question. |
| Punctuation and casing | Downstream LLM quality and readability. |
| Speaker labels | Not needed for a monologue. Needed only if a user records a conversation, which is out of scope for now. |
| Cost that scales | A heavy user may record 30 to 60 minutes a day. |

### Option A: Apple's on-device engine (iOS), later private mode

Apple's `SpeechAnalyzer` / `SpeechTranscriber` (iOS 26 and later) runs fully on the device.

- Reported by a third-party July 2026 benchmark on an M2 Pro: 2.12% word error rate on LibriSpeech test-clean and 4.56% on test-other, ahead of Whisper Small (3.74% and 7.95%). It transcribed a 34-minute video in 45 seconds, which is about 12 to 40 times real time.
- Built for long-form audio with no duration cap, unlike the old `SFSpeechRecognizer`.
- About 30 locales. No custom vocabulary. No server fallback. iOS 26 or later only.
- Cost: free. Privacy: audio never leaves the phone.
- Caveat: the benchmark is clean read speech on a Mac chip, not a phone with a noisy room.

### Option B: Whisper-family models on the device (iOS and Android), later private mode

Runtimes: WhisperKit (Core ML, iOS 16 and later), whisper.cpp, sherpa-onnx, LiteRT and ExecuTorch builds. Arm publishes int8 Whisper tiny, base, small and medium builds for Android.

- 100+ languages, strong accuracy at the small and larger sizes, and one model that behaves the same on both platforms.
- Benchmark above: Whisper Small 3.74% and 7.95%, Base 5.42% and 12.51%, Tiny 7.88% and 17.04%. Larger models are better but heavier. Large v3 Turbo took 101 seconds for the 34-minute clip on the M2 Pro, which a phone would do more slowly.
- Costs: model downloads (tens to hundreds of MB), CPU, GPU or NPU time, battery and heat. Transcribing an hour on a phone is a background job, not an instant one.
- Whisper has known failure modes on long audio (hallucinated text in silence, repetition loops), so audio needs to be cut with voice-activity detection before decoding.

### Option C: Other on-device models

NVIDIA's Parakeet and Nemotron streaming models, and new compact research models, are promising and fast on servers. One recent paper (Nemotron-0.6B, int4, 0.67 GB, 8.2% average streaming WER) benchmarked only on a 32-core server and reports no phone measurements. Treat these as watch-list items until someone has run them on a mid-range Android phone.

### Option D: Android's built-in recognizer

Android offers an on-device `SpeechRecognizer` on supported devices. It is aimed at short dictation and varies by manufacturer and OS version. **Unverified** for long-form use. A reasonable candidate for a quick check, not for the foundation.

### Option E: Cloud transcription APIs (first version)

Prices below are per audio minute for batch (non-streaming) use, as listed by a third-party aggregator on 2026-12-25. **Verify against vendor pages before relying on them.**

| Provider and model | Per minute | Per hour | Notes |
|---|---|---|---|
| Groq Whisper Large v3 Turbo | about $0.0006 | about $0.04 | Estimate derived from inference pricing |
| OpenAI gpt-4o-mini-transcribe | $0.003 | $0.18 | |
| Deepgram Nova-3 | $0.0036 | $0.22 | Diarization is an add-on |
| AssemblyAI Universal | $0.0037 | $0.22 | |
| ElevenLabs Scribe | $0.004 | $0.24 | Diarization included |
| OpenAI gpt-4o-transcribe | $0.006 | $0.36 | |
| Google Chirp 2 | $0.0048 | $0.29 | |
| AWS Transcribe | $0.024 | $1.44 | Much dearer |

A heavy user at 30 minutes a day is 15 hours a month, which costs between about $0.60 (Groq) and $5.40 (OpenAI top tier). That is small next to the LLM cost of processing, and small enough to include in a subscription or leave to a bring-your-own-key option.

- Pros: best accuracy on hard audio, no model on the phone, identical behaviour on both platforms, easy to swap vendors.
- Cons: audio leaves the device, so consent and vendor terms matter ([E-019](decisions.md), [E-021](decisions.md)). Requirements: zero retention of the audio, no training or human review, a data-processing agreement, and short-lived client credentials where the vendor supports them so the audio does not cross our servers ([E-020](decisions.md)). Retention terms, file size limits and credential support are **unverified** for every vendor above. Uploads on mobile networks need resumable background transfer, and long files may need chunking at pauses.

### Comparison

| | On-device (Apple), later | On-device (Whisper-family), later | Cloud batch (first version) |
|---|---|---|---|
| Privacy | Best | Best | Audio reaches a vendor: needs consent, zero retention |
| Accuracy on messy speech | Unknown, good on clean | Good, depends on model size | Best |
| Cost to us | None | None | Cents per hour |
| Works with no connection | Yes | Yes | No (audio waits in the queue until online) |
| Battery and heat | Low (optimised engine) | Moderate to high | Low (upload only) |
| Android | No | Yes | Yes |
| Languages | About 30 | 100+ | 50 to 100+ |
| Build effort | Low on iOS | Moderate, two platforms | Low |

### Recommended shape

Put transcription behind one interface (`Transcriber`: audio file in, timestamped segments out, with the engine and model version recorded on the result). The first implementation uploads to a cloud vendor. An on-device implementation (Apple's engine or a Whisper-family model) can be added for the private mode without touching the rest of the app. Audio is kept on the device until processing is done, so a transcript, or a doubtful span of it, can be redone, with a different vendor if needed, only while the audio exists. Store per-segment confidence with each transcript and let the user correct the text, because after the sweep the transcript cannot be redone.

See [conclusions.md](conclusions.md) for the engines to start with.
