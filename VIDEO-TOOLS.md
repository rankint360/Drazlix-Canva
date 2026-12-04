# Drazlix Video, Audio and Code — feature set 5

Open `/video.html` for the editor and `/code.html` for the pending set-4 interactive-experience builder. The app is static and browser-local. No new runtime dependency or cloud account is required for local tools.

## Video timeline and composition

Import browser-decodable video/audio, PNG/JPG/WebP images or GIFs. Add sources to a sequential timeline, select a clip to trim in/out points, split at the playhead, delete/cut, duplicate, reorder by buttons or drag/drop, and merge the sequence through export. Each clip has speed (0.25–4×), mute/volume, rotation, horizontal/vertical mirroring, normalized crop, Fill/Fit framing, filters, color/brightness controls, blur, simple local enhancement, chroma-key color/tolerance, outgoing transition and motion path controls.

Transitions: cuts, dissolve, wipe and slide; overlap is bounded by half of each adjacent clip. Motion: zoom, left/right pan, float and custom start/end position/scale. This is a sequence editor with timed text/audio tracks, not a full multitrack video compositor. Source images create local image-to-video sequences through motion and export; generative image-to-video requires a provider.

Timed editable titles/text watermarks support color, position, opacity, size, and fade/rise/typewriter motion. Captions support manual edits, SRT/WebVTT import/export and burned-in rendering. Text is rendered literally through Canvas, not evaluated as markup.

## Audio and timing

Timeline audio mixing uses OfflineAudioContext. Source clip sound is included when the browser can decode it; known bundled sample video clips are silent. Undecodable source audio is reported rather than claimed to be present. Separate audio tracks support source in/out, start, volume, looping, fades, rate and processing. Audio can extend the composition beyond the visual sequence; the canvas background is shown after footage ends.

- Extract selected source/trimmed audio as PCM WAV; download the timeline mix as WAV.
- Local voice enhancement uses filtering/compression; telephone and robot effects are procedural.
- Rate changes pitch and duration together. Slow motion repeats available frames, with no interpolated frames or formant correction.
- Stereo center reduction subtracts left/right content, reducing all centered sounds. It is not neural vocal isolation; a mono source is retained.
- Local Beat Sync detects energy onsets in a selected music track and trims available clips to those intervals. It is approximate, reversible, and does not infer semantic highlights.
- Browser text-to-speech provides a listening preview only. Downloadable AI voiceovers require a service.

## Recording

Microphone, camera+microphone and screen/window/tab capture use browser MediaRecorder and require user-initiated browser permission in a secure context. Screen audio availability depends on the browser and sharing selection. Recording stops automatically after 60 seconds, fixes WebM duration metadata, stops owned capture tracks and adds the result to the local library. Hardware permission flows were not exercised against the owner's real devices; tests use synthetic video/audio streams.

## Export and practical limits

- WebM sequence export with audio, in real time, selected range up to 120 seconds and maximum edge 1280 px. Native MP4 is shown only when MediaRecorder reports an available encoder. No bundled FFmpeg/native transcoder is included; other codecs/containers use the service adapter. Frame rate depends on browser rendering/seek speed.
- Animated GIF export: up to 6 seconds, 480 px, 10 fps, 20 million total output pixels, fixed 256-color palette, no sound. Imported GIF editing is limited to 120 frames and 40 million decoded pixels per source.
- PCM WAV range audio mix; PNG current-playhead still; SRT and WebVTT captions; editable project JSON embedding all source media.
- Sources <=25 MB raw, 10 minutes, 8192 px. Canvas 100–3840 px. Projects <=100 clips, 60 source assets, 16 audio tracks, 100 overlays and 1000 captions; maximum 128 MB encoded media. Imported project file <=120 MB. Large media remain limited by browser memory and IndexedDB quota.
- Drafts use IndexedDB `drazlix-video`, separate from Studio/Photo. History is bounded by count/serialized memory; export a project backup before clearing browser storage.
- Chroma-key removal works for simple colored backgrounds, composited onto the canvas background. Semantic video removal/enhancement, complex cleanup, transcription, translation, dubbing, neural audio/voice processing, generated reels/scripts and semantic repurposing need an external service.

## Drazlix Code — pending set-4 item

Describe an interactive experience. Local recipes create six supported types: calculator, quiz, flashcards, poll, timer and checklist. Prompt keywords select a type; quoted titles and hex colors customize its appearance. Edit the generated JSON specification to refine fields, questions, cards, choices and copy. Preview the working experience in a sandboxed iframe; export standalone HTML or editable JSON. The builder saves the latest specification locally.

A connected code operation can produce custom content in this validated specification. This release does not execute arbitrary AI-generated scripts, arbitrary calculator formulas or unrestricted website/app source. Poll voting is local demonstration state, not a shared survey backend. See `dist/code-engine.js` for the safe data-to-HTML runtime.

## Provider integration

`dist/video-service.js` supplies 15 advertised operation names, session-only connection/token handling, capability discovery, cancellation and timeout. `video-service-contract.txt` defines requests and typed responses for transcription/translation/dubbing, TTS, background removal, enhancement/isolation/voice changing, conversion, image-to-video, reels/scripts/repurposing, and Code.

No live provider is configured or used during QA. The existing `ai-service.js` and `photo-ai.js` contracts remain unchanged. Integrated external apps are not installed or implied. Provider credentials, endpoint deployment, budgets and rights must be configured by the owner/server implementer.

## Verification

The new browser suites cover timeline splitting/reordering, transforms, keying, motion, subtitles, PCM mixing/onset detection, malformed project rejection, playable WebM with changing frames and an audio track, GIF frame decoding, audio extraction from an encoded video, drafts and mobile layout. Synthetic stream tests cover all three recording modes and cleanup, audio effects and center cancellation. Provider fixtures cover 14 video/audio operations plus Code, invalid media/ranges, cancellation, discovery and token clearing. Interactive tests exercise all six types and actual inputs/scoring/timer/card/vote/checklist behavior, HTML export, persistence and escaping. These are local/fixture tests, not evidence of a live AI provider.
