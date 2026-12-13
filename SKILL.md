# Toon Shorts Production — house layer over the toon-shorts-pack

> **RULING LUGAS — 6 Dec 2026 08:29 WIB (skill-conflict settlement):** SCOPED EXCEPTION approved by lugas: within the toon/cartoon pipeline ONLY, this skill's own style stands — Anton thumbnail font and bottom-position subtitles are permitted here. The Anton ban and the MarginV subtitle standard still govern the three news/education channels (DoyanBelajar, BlockTruth, Paloetive) and are NOT relaxed by this exception.

Base pack: `~/workspace/toon-shorts-pack/` (Remotion + Three.js; 2D stick figures in a stylised 3D toon world, 9:16). Installed 27 Nov 2026 on lugas's order. VM-specific facts (port-probe patch, swangle GL, benchmarks) live in `~/workspace/toon-shorts-pack/VM-NOTES.md` — read it before any render. This file is the improvement layer lugas ordered on 30 Nov 2026 ("tambahin biar lebih baik dan sempurna, masukin ke skillnya"): everything below ADDS to the pack's own workflow and wins wherever the two disagree.

## House adaptation — how lugas works

- Execute first, report briefly in casual Indonesian; a video is done only after the final file itself passes the duration gate and the contact-sheet check in this skill — never on a render log.
- Note the skills used in the video folder's notes / BUILD_NOTE. If any part of this pipeline conflicts with a current lugas order, the order wins and the conflict is flagged to him, not silently followed.
- Content lugas ordered deleted or stopped is never revived as a test or a re-render.

## Process gate

- The pack's files trip the platform security check (happened 27 Nov and again 30 Nov). Running its engine (setup, stills, renders) needs lugas's explicit go-ahead in the conversation where the flag fires; his 27 Nov override ("langsung install") covered that install, not future runs. Reading and planning need no gate.

## Improvements over the stock pack

1. **Indonesian word alignment via faster-whisper, never the pack's aligner.** The pack's `tools/voice/align.py` uses pocketsphinx ENGLISH only — useless for Indonesian scripts. Proven replacement (Semut Meledak, 27 Nov): transcribe the trimmed voiceover with faster-whisper (base model, `word_timestamps=True`, language `id`) and map the words 1:1 onto the script tokens. Timings are measured, never guessed.
2. **Voiceover verification gate BEFORE any render.** Rendering is the expensive step on this CPU-only VM, so no frame renders until the narration passes: Whisper detects Indonesian (prob ≥ 0.9), the transcript matches the script, and total duration matches the frame budget. A failed gate is fixed in audio, never discovered after a render.
3. **Dubbing plan from scratch, per script.** Read the script word by word and decide from its words which sentences are slow-with-pauses, normal, or fast-broken — never copy a previous video's tempo pattern. When the video belongs to one of lugas's channels, that channel's current voice standard applies (see its rules file); for standalone tests, use the voice lugas picked for the test.
4. **Progressive subtitles, house standard.** Replace the pack's caption defaults with the approved floating-text spec: chunks of 3–4 words cut at punctuation from the script, each word revealed exactly at its spoken boundary, spoken words white bold with thick black outline, the word currently spoken in yellow (#FFD400), positioned at the very bottom so it never covers the character. One subtitle layer only.
5. **Hook and thumbnail discipline.** The first 3 seconds carry the strangest true claim of the script — no slow openers. Keep a title card in the first ~1 second (hero frame + big title) so frame 0 works as the grid thumbnail, and also export a standalone thumbnail JPG: Anton font, text never cut off, text factually accurate and open-loop (a question or the phenomenon only — never the mechanism or answer).
6. **Visual–narration literal match.** Every scene's animated visual must show exactly what the narration says at that second — the named animal, object, or action. No generic filler scenes. If a scene cannot depict the sentence, reword the sentence.
7. **Fact-check before scripting.** Every factual claim in the script is verified against a real source first (Semut Meledak: ZooKeys 2018 — only minor workers explode; majors plug the nest). Record the sources in the video's folder.
8. **Render discipline for a CPU-only VM.** Order of work: per-scene stills QA (fix composition in stills, where it is cheap) → draft render at 720x1280 → full render only after the draft is approved. Render in parts of 120 frames with a skip-if-complete check (ffprobe duration per part) so a VM replacement never loses finished frames; concatenate only when every part verifies. Measured on this VM: draft ≈ 4.21 s/frame, final 1080x1920 ≈ 9.33 s/frame at concurrency 1 — quote durations from these numbers, never from hope.
9. **Duration gate on the finished file.** Before delivery, ffprobe the final MP4: video duration must ≈ audio duration and the frame count must equal the composition's. A mismatch means a broken file — never deliver it (lesson paid for on BlockTruth's SAFU Short, 28 Nov).
10. **Visual proof before delivery.** Extract a 1-fps contact sheet of the finished draft and actually look at it: characters on-model, subtitles placed right, no black gaps. "Rendered" is not "checked".
11. **Music and SFX.** A low music bed is always present. SFX come from the pack's generated library (21 files, `~/workspace/toon-shorts-pack/sfx/`) and are placed only where the on-screen action matches the sound.
12. **VM-survival bookkeeping.** Everything a video needs lives in its own folder under `02-videos/<slug>/`: script, voiceover, word timings, scene code reference, parts, render log, sources. After every finished video, append one lesson (what worked, measured s/frame, what to fix next time) to that folder's notes and to VM-NOTES.md when it is a machine fact.

## Known limits of the base pack

- No GPU on this VM: GL backend is swangle (CPU SwiftShader); long full-res renders take hours — draft-first is not optional.
- `engine-hifi` is not installed (setup ran with WITH_HIFI=0).
- Any `npm install` that refreshes `@remotion/renderer` wipes the port-probe patch — re-apply it (see VM-NOTES.md) before the next render.

## Test video on file

- "Semut Meledak" (DoyanBelajar test, NOT a channel post): composition `SemutMeledak` in the engine, 960 frames at 720x1280/30fps ≈ 32 s. Render state 30 Nov: parts 0 (240 frames) and 1a (120 frames) complete and verified on disk; ~600 frames remain (≈ 45 min at draft speed) via `render_resume2.sh`, which skips completed parts. On completion: duration gate + contact sheet, register assets in the pack's `rules/ASSET-LIBRARY.md`, then send the MP4 to lugas.
