# SIH 26029 Video — First-Pass Editorial Audit

## Source file facts
- Source: `WhatsApp Video 2026-10-10 at 5.38.20 PM.mp4`
- Duration: 213.365 s (3:33.365)
- Video: H.264, 478 × 850 portrait, 24000/1001 fps
- Audio: AAC, mono, 44.1 kHz
- Visual inspection: one continuous presenter shot with a mostly fixed camera and curtain background. The shot has natural hand gestures, but no visible cutaways to project hardware, HMI, measurement chain, test report, or architecture.

## Key editorial judgment
The script timeline targets 120 seconds; the existing recording runs 213.365 seconds. Only the presenter video was present in the mounted working folder at edit time; the three project photos and 30-second screen recording were not present. The draft therefore keeps the original clip and all original audio intact and adds designed technical overlays/cutaway-style graphics. It is NOT a verified two-minute cut and does not claim that missing hardware/screenshots are real footage.

## Provisional overlay timing
To avoid putting visuals on unrelated sentences without a word-level transcript, the visual script timeline is proportionally mapped onto the uncut 213.365-second recording. Exact speech-to-text alignment is not available in this runtime; timings below are provisional, not verified utterance boundaries.

| Section | Source in | Source out | Visual |
|---|---:|---:|---|
| The Problem | 00:00.000 | 00:35.561 | Problem scope, Accuracy/Repeatability/Safety/Automation, MCB→Fault→R+XL→High I→Risk, “Up to 10,000 A” marked as problem scope only |
| Our Idea | 00:35.561 | 01:14.678 | Low-energy Phase-A approach; explicit distinction from 10 kA source |
| HMI | 01:14.678 | 01:28.902 | Illustrative Raspberry Pi HMI overlay; not represented as a real screenshot |
| R + XL | 01:28.902 | 01:44.905 | Relay bank, resistor/inductor selection, interlock concept |
| STM32 | 01:44.905 | 02:02.685 | Profile → State Machine → Timer → ADC + DMA |
| Measurement | 02:02.685 | 02:20.466 | 20 mΩ Kelvin shunt → AMC1301 / AMC1311 → STM32; label indicates design path |
| Data | 02:20.466 | 02:34.690 | 40 kS/s, 25 μs, derived metric labels and explicitly illustrative waveform |
| Result | 02:34.690 | 02:40.024 | Raw data → Analysis → Report |
| Safety | 02:40.024 | 03:06.695 | E-stop, guard, thermal, OC latch, heartbeat, source-off verification |
| Complete system | 03:06.695 | 03:22.697 | System architecture cutaway |
| Closing | 03:22.697 | 03:33.365 | Phase-A scope, qualified future source, scalable platform; SIH 2026 / PS 26029 |

## Audio / word-level analysis status
- The source AAC audio stream is copied into the draft without re-encoding; its encoded-packet stream hash matches the original. No intentional speech edits were made, so spoken content, pauses, and any repeated words remain unchanged. Video is normalized to constant 24000/1001 fps and receives a subtle color correction.
- Automated transcript testing did not produce reliable recognition for this recording. Therefore an exact transcript, word-by-word repetition count, and word-level in/out points have **not** been verified. No words were guessed or deleted.
- `pause_candidates.csv` contains 29 regions flagged by an audio low-level detector using a −35 dB threshold and ≥0.50 s duration. These are only listening candidates: a quiet word, breath, or room noise can be flagged too. Do not delete them blindly.

## Visual / finishing assessment
- Source and output are portrait at 478 × 850; keeping native resolution preserves the available captured detail without artificial upscaling.
- Rendered output: 478 × 850 portrait at 24000/1001 fps (kept at source resolution to avoid pretending that upscaling restores missing detail). Subtle contrast/saturation correction, chapter badge, cyan/blue technical UI panels, controlled fades, diagrams and data overlays.
- The waveform is marked illustrative rather than live measured data. The HMI panel is marked illustrative rather than a genuine app capture. The “up to 10,000 A” text is explicitly marked as the problem scope only; the Phase-A prototype is not represented as generating 10 kA.
- Do not state IEC compliance or validate safety functions from graphics alone. The actual prototype, calibration, interlocks, and safety functions must be demonstrated and verified separately.

## Assets needed for a final evidence-based cut
The three project photos and 30-second HMI/screen recording need to be uploaded to this conversation to replace the illustrative HMI and relevant diagrams with real project evidence. The current first-pass edit is usable as a design draft, not the final asset-integrated master.