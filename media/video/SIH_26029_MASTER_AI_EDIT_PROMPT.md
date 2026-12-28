# MASTER PROMPT — SIH 2026 VIDEO EDIT (PS 26029)

You are a senior documentary / product-launch video editor, dialogue editor, motion-graphics designer and sound designer. Do not just give suggestions: inspect the actual uploaded files, create an evidence-based edit plan, execute the edit if your environment supports it, export a final master, and deliver the editable project or a truthful frame-accurate edit decision list.

## INPUTS — inspect all of them first
1. `WhatsApp Video 2026-10-10 at 5.38.20 PM.mp4` — original presenter video and original narration. Use this as the source of truth.
2. The complete SIH master script pasted below / attached by the user.
3. Three real project photos (when attached).
4. One approximately 30-second real screen recording (when attached).
5. Optional previous overlay draft may be referenced for style ideas only; do NOT use its proportional timings as true speech alignment and do NOT treat any illustrative graphics in it as real prototype footage.

If a listed project photo or screen recording is absent from your accessible inputs, state that exact missing asset. Continue with well-labelled vector diagrams only; do not fabricate photographs, fake screenshots or claim that missing files were used.

## PRIMARY GOAL
Create a polished, credible, competition-ready SIH 2026 engineering video using the original recorded voice as the only narration source. Produce TWO edits if the environment supports it: (A) a natural full-meaning version preserving all important narrated points (likely longer than 2:00), and (B) a concise competition cut targeting ~2:00 by selectively removing lower-priority whole phrases/clauses from the original recording. Never re-record, clone or synthesize narration. The original presenter footage must remain part of the video, intercut with the user's real project photos, real screen capture, clean technical diagrams, restrained motion graphics and readable captions. Use the script as content/sequence guidance. The video must feel paced and evidence-led—not like a static presenter with giant panels over it.

## NON-NEGOTIABLE SPEECH ANALYSIS — DO THIS BEFORE CUTTING
1. Decode the source audio and produce a full verbatim transcript with word-level or as-fine-as-available timestamps. The speaker may have an Indian-English accent; verify technical terms carefully. Use audio listening plus ASR; do not trust one automatic transcript blindly.
2. Align transcript against the supplied script sentence by sentence. Categorize each passage as: exact match, harmless wording variation, repeated word, false start/restart, filler, long pause, unclear audio, or extra/unplanned content.
3. Build a source-time table for every sentence and each candidate repeated word. For every proposed cut, provide `source_in`, `source_out`, exact quoted words, reason, confidence, and whether it is safe to remove. No cutting on guessed word boundaries.
4. Review low-audio regions manually. Do not classify low volume as silence automatically. Preserve breaths that keep delivery natural, and do not cut quiet consonants, initial/final syllables or a short dramatic pause that improves a point.
5. For the full-meaning version, remove only confirmed duplicate word fragments, false starts, unnecessary fillers and true dead air. For the concise 2:00 version, you may remove documented lower-priority full clauses/sentences from the original voice track, but preserve the essential problem, low-energy Phase-A distinction, system architecture, measurement approach, core safety description and future-source qualifier. Never cut words inside a technical term or remove safety/scope context. List every removed phrase verbatim in the EDL. Repair cuts with short audio crossfades and matching room tone.
6. Do not replace, clone, synthesize or rerecord the speaker's voice. Preserve original voice timbre. Mild dialogue cleanup and moderate time compression are permitted; keep speech natural. Do not accelerate above about 1.15× without explicitly reporting the problem. Do not force the 3:33.365 source into 2:00 by blindly speeding it to approximately 1.78×.
7. If no reliable transcript/forced alignment is available in your environment, DO NOT invent a repeated-word list or exact source timestamps. Return the transcript as “unverified”, mark all word-level cuts as unresolved, use only verified non-speech edits, and report the limitation honestly.

## KNOWN SOURCE FACTS / STARTING POINTS
- Original source duration: 213.365 seconds (03:33.365).
- Native picture: portrait 478 × 850; H.264; nominal ~23.976 fps, slightly variable timing.
- Audio: AAC mono 44.1 kHz.
- Single continuous talking-head take; speaker remains near centre against curtain background; natural hand gestures occur. At roughly the 100-second sampled frame a hand reaches the face/glasses, so avoid splicing directly through that gesture unless a real cutaway covers it cleanly.
- Current working folder audit found 31 low-audio regions totalling about 25.506 seconds. They are listening candidates—not verified silence and not a repeated-word list. See `pause_candidates.csv` if provided. Removing them alone cannot close the 93.365-second gap to a two-minute target.
- The supplied script text is approximately **379 spoken words**: at 150 words/minute that is about 2:32 of clean speech; fitting all of it in 2:00 would require roughly 190 words/minute before pauses, which is too fast for a clear technical pitch. This is why the prompt asks for both a natural full-meaning edit and a concise 2-minute cut with documented deletions.
- The following coarse ranges were made only by proportional time mapping and are NOT accurate speech boundaries. Use them only to locate/search for each section, then replace every boundary using transcript alignment:
  * Problem ~00:00.000–00:35.561
  * Our Idea ~00:35.561–01:14.678
  * HMI ~01:14.678–01:28.902
  * R + XL ~01:28.902–01:44.905
  * STM32 ~01:44.905–02:02.685
  * Measurement ~02:02.685–02:20.466
  * Data ~02:20.466–02:34.690
  * Result ~02:34.690–02:40.024
  * Safety ~02:40.024–03:06.695
  * Complete System ~03:06.695–03:22.697
  * Closing ~03:22.697–03:33.365
  These are not approved in/out points. Do not cut at these boundaries merely because they are listed here.

## SCRIPT-ALIGNED FINAL PROGRAM TIMELINE — 120-SECOND DESIGN
Use this as final program time, not original/source time. If the truthful audio cannot fit this runtime, keep the claims and intelligibility; report the closest sensible duration rather than mutilating speech.

### 00:00–00:20 — THE PROBLEM
- 00:00–00:03: Open on a clean MCB close-up if one of the user's actual photos supports it; otherwise use a simple vector MCB symbol. Short opening title/shot, not a template intro.
- 00:03–00:07: Animate MCB → FAULT with a thin line travelling through the schematic.
- 00:07–00:13: Bring in four clean chips: ACCURACY / REPEATABILITY / SAFETY / AUTOMATION, synced with narration.
- 00:13–00:17: Display 0.5–63 A and SP / SPN / DP / TP / FP only as the SIH problem range/types stated in the script.
- 00:17–00:20: Hero typography “UP TO 10,000 A” with a clear qualifier such as “PROBLEM SCOPE / FUTURE QUALIFIED SOURCE”, never implying the Phase-A prototype actually generates 10 kA.
- Motion/SFX: fast thin-line draw, two or three small interface ticks, one restrained low impact under the 10 kA scope reveal; no exploding breaker, lightning arc or dangerous-looking sparks.

### 00:20–00:42 — OUR IDEA
- 00:20–00:25: Use the best genuine project photo as a short evidence cutaway or side picture-in-picture; do not hide the speaker's face.
- 00:25–00:31: Kinetic type question “CAN WE BUILD THE INTELLIGENCE FIRST?”
- 00:31–00:37: Explain through diagram: HIGH-ENERGY SOURCE separated from AUTOMATION / MEASUREMENT / SAFETY.
- 00:37–00:42: Label “PHASE-A • BOUNDED LOW-ENERGY PROTOTYPE”.
- Motion/SFX: one smooth whoosh and restrained reveal; no sci-fi effects.

### 00:42–00:50 — LOCAL HMI
- Insert the actual 30-second screen capture, choosing the clearest real interaction that corresponds to spoken narration. Trim its own source in/out according to what is visible; do not use all 30 seconds if it makes this section drag.
- Call out Frequency / R + XL / Test Profile only if the real screen visibly has those controls. Use small zoom/cursor highlight, not fake UI.
- Motion/SFX: gentle UI focus rectangle and a quiet click on the real interaction.

### 00:50–00:59 — R + XL AUTOMATION
- Use an actual photo if available; otherwise a schematic of Source → Relay Bank → R + XL Network.
- Animate one route highlight and show the interlock caption only if the uploaded design/evidence supports that exact behavior.
- Motion/SFX: 1–2 quiet relay clicks maximum, one simple route-draw animation.

### 00:59–01:09 — STM32 REAL-TIME CONTROL
- Use real NUCLEO-F446RE image if one exists in user assets; otherwise simple labelled vector board/block.
- Animate `PROFILE → STATE CONTROL → TIMER → ADC + DMA`; keep these labels legible and technically correct.
- Motion/SFX: subtle digital pulse/ticks. No fake glowing PCB rendering.

### 01:09–01:19 — MEASUREMENT
- Simple technical flow: 20 mΩ KELVIN SHUNT → AMC1301 / AMC1311 ISOLATED SENSING → STM32.
- Show the separation between source measurement domain and digital-control side. Do not imply isolation design has been certified.
- Motion/SFX: thin trace draw and one subtle signal ping.

### 01:19–01:27 — DATA ACQUISITION
- Reveal `40 kS/s` and `25 µs SAMPLE INTERVAL` with clean typographic emphasis.
- Show waveform only if it is a real capture; otherwise label it “ILLUSTRATIVE WAVEFORM”.
- Then reveal `Vrms | Irms | Ip | I²t | R | X | PF`. Only call outputs calculated/implemented if supported; otherwise mark derived/planned metrics.
- Motion/SFX: smooth waveform trace animation and quiet scanning sound, no 40 kHz audible ticking.

### 01:27–01:30 — RESULT / REPORT
- Quick readable `RAW DATA → ANALYSIS → REPORT`; no miniature unreadable dashboard.
- SFX: one gentle confirmation/UI click.

### 01:30–01:45 — SAFETY
- 01:30–01:33: E-STOP / GUARD.
- 01:33–01:37: THERMAL / OVER-CURRENT.
- 01:37–01:41: HEARTBEAT / WATCHDOG.
- 01:41–01:45: SOURCE-OFF VERIFY / TEST PERMIT REMOVED.
- Use “designed”, “implemented”, “tested” and “verified” precisely; diagrams alone cannot prove a safety feature has passed validation.
- SFX: quiet mechanical clicks in sync; no loud sirens.

### 01:45–01:54 — COMPLETE SYSTEM
- Build vertically in sequence: OPERATOR → LOCAL HMI → RASPBERRY PI 3B+ → ISOLATED COMMUNICATION → STM32 NUCLEO-F446RE → R + XL CONTROL / V-I MEASUREMENT → DUT → RAW DATA / ANALYSIS / REPORT.
- Highlight the active block in cyan while speaking about it; keep all text phone-readable. Use 2D diagram rather than spinning 3D.
- SFX: gentle per-block ticks and a short restrained build-up.

### 01:54–02:00 — CLOSE
- 01:54–01:56: “₹15,000-CLASS EXTERNAL-COMPONENT BUDGET” only if the budget basis is supported.
- 01:56–01:58: “DESIGNED TO SCALE WITH A QUALIFIED HIGH-CURRENT SOURCE”.
- 01:58–02:00: final title and `SIH 2026 | PS 26029`, with `CONTROL • SAFETY • MEASUREMENT • AUTOMATION • SCALABILITY` if readable.
- Music resolve and one subtle final hit; fade cleanly.

## MOTION DESIGN / GRAPHIC RULES
- Editorial style: premium engineering explainer / industrial product film, not a gaming trailer.
- Colours: dark navy/charcoal, one cyan/teal accent, off-white text, and limited warm amber for caution/roadmap only. Use consistent grid, rounded corners sparingly, small chapter indicator and coherent line/icon weights.
- Type hierarchy: one strong heading + at most 3–5 supporting labels; no walls of tiny text. Use a modern sans-serif with good numeric clarity. Captions must not collide with graphics.
- Camera: portrait 9:16 story. The source resolution is low, so upscale carefully to 1080 × 1920 for delivery but never state that detail has been restored. Preserve face/eyes, natural skin and navy polo. Apply small 2–4% push-ins only on chosen beats, not continuous zoom.
- Keep presenter as visual anchor; use brief real-photo / screen-record cutaways. Avoid opaque graphics covering the face or the presenter's hand gestures. Transition mainly on sentence/gesture boundaries, not mechanically every 2 seconds.
- Use 6–10 frame dissolves only where appropriate; simple cuts are preferred. Use 8–14 frame fade/slide for infographic elements. No constant particles, glitch effects, bounce, fake lens flares or gratuitous swooshes.

## COLOUR GRADE
- Correct white balance/exposure first, preserve skin tone, lightly reduce curtain distraction only if needed, modest contrast curve/saturation, mild noise cleanup and no aggressive sharpening/beauty smoothing. Avoid a heavy teal-orange LUT. Keep the dark-blue polo detail and highlights in glasses under control.

## AUDIO / SOUND DESIGN
- Dialogue always dominates. Gentle denoise only; high-pass around 70–90 Hz if rumble exists, light EQ/compression/de-essing where required. Do not gate out breaths or consonants.
- Optional royalty-cleared instrumental bed, modern restrained engineering/corporate electronic, no vocals; automate low under speech (starting point 22–30 dB below dialogue). Avoid copyrighted/melodic vocals.
- SFX around 18–24 dB below dialogue as a starting point: a soft opening accent, UI click, 1–2 relay clicks, signal sweep, report click, safety switch click, final restrained impact. Avoid arc/explosion noises and alarm overload.
- Final mix around -16 LUFS integrated and ≤ -1 dBTP true peak; check audibility on small speakers. Create short crossfades/room-tone bridges at speech edits.

## ENGINEERING TRUTH / NO HALLUCINATED EVIDENCE
- This is the SIH 2026 PS 26029 project: “Automated High-Current Short-Circuit Test System for IEC 60898-1:2015 MCB Compliance”.
- Phase-A is a bounded low-energy prototype. Do not show or state that it already generates 10,000 A or that it is IEC-certified/compliant. A qualified high-current source is a future integration path. Put “problem scope / future qualified source” near 10,000 A text when needed.
- Never fabricate a real HMI, test result, calibration certificate, waveform, report, safety validation or hardware shot. If a graphic is illustrative, label it `ILLUSTRATIVE` / `CONCEPT` where ambiguity is possible.
- A graphic of E-stop / guard / thermal / over-current does not prove hardware implementation. Use claims only supported by supplied script and evidence; flag unsupported claims for confirmation.

## REQUIRED ANALYSIS FILES BEFORE/ALONGSIDE EXPORT
1. Verbatim transcript CSV with source start/end for each word or phrase, confidence, and exact script match status.
2. Duplicate/repetition/false-start table with exact repeated words, first occurrence, second occurrence, proposed source in/out and confidence. If no duplicate is audible, write “none confirmed”; never guess.
3. Pause review table listing start/end, measured duration, context words, decision (keep/cut/shorten), and reason. Treat low-volume detector regions as review candidates only.
4. Frame-accurate edit decision list CSV with source in/out, final timeline in/out, exact operation, words removed, reason, transition and audio repair.
5. Final program timeline and motion-graphics/SFX cues.
6. English SRT captions.
7. Native project file if possible, otherwise EDL/XML/JSON compatible with the available editor; say truthfully if an editable project cannot be produced.
8. Final rendered MP4, preview/contact sheet and QC report.

## EXPORT SPECIFICATION
- Portrait 1080 × 1920, constant 23.976 fps, H.264 high-quality (roughly 12–20 Mbps), AAC 48 kHz audio. Preserve original narration source; export stereo only if a music/SFX mix is added.
- Verify the complete video decodes, audio is in sync, no black frames or graphic collisions appear, captions are readable, and final title stays long enough to read.
- Review the first 5 seconds, all 11 section transitions, any speech cut, and the final 5 seconds. Do not report an export finished until the file exists and has been checked.
- Target 2:00 ± 5 seconds only if supported by natural speech editing. Export both the best natural full-meaning version and the ~2:00 concise version when feasible. For the concise version, every narration deletion must be logged verbatim and must use the original voice recording. If two minutes cannot be reached without unnatural speed or removing essential meaning, report the best achievable runtime and clearly state which constraint conflicts; never silently destroy intelligibility.

## OUTPUT STATUS REPORT
At the end, report: exact final runtime; actual source assets used; whether the repeated-word list was verified; how many speech cuts were made; final audio settings; any remaining uncertainties; and links to the actual output/project/EDL/transcript. Do not claim any deliverable exists unless you have actually created and verified it.

## USER'S SCRIPT (content source)
Use the user's full SIH master script exactly as supplied in the conversation. Preserve these sections and claims, subject to the engineering truth guardrails above:
1. THE PROBLEM — MCB safety, controlled test current/impedance/power factor, waveform capture, repeatability, 0.5–63 A, SP/SPN/DP/TP/FP, up to 10,000 A problem scope.
2. OUR IDEA — limited lab resources; build intelligence first; separate high-energy source from automation/measurement/safety; bounded low-energy prototype.
3. LIVE PROTOTYPE — local Raspberry Pi HMI; frequency/R/XL/profile; relay bank and interlock; STM32 NUCLEO-F446RE real-time control; isolated voltage/current sensing and 20 mΩ Kelvin shunt; 40 kS/s / 25 µs; derived metrics; raw data, analysis and report.
4. SAFETY — emergency stop, guard, thermal, hardware over-current, heartbeat and source-off verification; critical faults remove test permit and prevent auto-rearm, if this is supported by the submitted design/implementation.
5. COMPLETE SYSTEM — operator to local HMI, Raspberry Pi, isolated communication, STM32, R + XL control and V/I measurement, DUT, raw data/analysis/report.
6. CLOSING — stated ₹15,000-class external-component budget, future qualified high-current source integration path, scalability, SIH 2026 / PS 26029.