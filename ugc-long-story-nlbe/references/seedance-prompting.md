# Seedance 2.0 Prompting

How to write Seedance 2.0 prompts for UGC long-story segments. Each segment is 8 seconds; the user stitches 4-6 of them in CapCut or AE.

## Base prompt template (per 8s segment)

```
Vertical 9:16 selfie-perspective shot. [LOCATION + LIGHTING].
[Age]-year-old [look] [woman/man] holding phone at arm's length,
front-camera framing with slight tilt.
Wearing [outfit — casual, anti-AI-symmetry].

0-4s: [EMOTION 1]. [Physical behavior 1]. Mouthing: "[Dutch text part 1]".
4-8s: [EMOTION 2, transition]. [Physical behavior 2]. Mouthing: "[Dutch text part 2]".

Camera: [static / subtle handheld / push-in].
Audio: vocal lip-sync to [character_id] voice, Dutch language, [tone descriptor].
```

## Emotion vocabulary (instead of "happy/sad")

Name the internal state, not the facial expression. Seedance 2.0 lip-sync survives explicit emotion names better.

### Hook beat
- `tension` — light unease, "something's off"
- `urgency` — "I have to say this" glance
- `mock-secrecy` — glanced around as if no one should hear
- `playful disbelief` — "you won't believe"
- `casual confidence` — "I'll tell you now"
- `mild conspiracy` — "between us..."

### Problem / Setup beat
- `quiet frustration` — tired of things that don't work
- `relatable annoyance` — "same crap happened to me"
- `wide-eyed innocence` — "I didn't believe it either"
- `eye-roll skepticism` — eye-roll, disbelief
- `mild irritation` — slight headshake
- `resigned amusement` — "of course"

### Reveal beat
- `revelation` — "oh, so that's how"
- `controlled excitement` — held-back enthusiasm
- `conspiratorial calm` — "quietly, inside info"
- `understated authority` — calm certainty
- `soft authority` — gentle expertise
- `quiet pride` — small smile, holding the answer

### Proof beat
- `quiet satisfaction` — soft smile with balance in hand
- `matter-of-fact pride` — "here's the proof"
- `understated triumph` — without overselling
- `calm authority` — "look for yourself"

### Objection-handle beat
- `gentle directness` — "I get the doubt"
- `reassurance` — "no, really"
- `soft objection-handle` — preempting the concern

### CTA beat
- `warm invitation` — friendly tone
- `low-key urgency` — "while you can"
- `casual gesture toward camera` — point down / at link
- `warm directness` — clear closing

## Physical behaviors (lip-sync survives)

Seedance 2.0 holds lip-sync DURING face/head motion, if movements are "organic":

✅ Safe during speech:
- Light nods (3-5 per 8 seconds)
- Touch chin, cheekbone, temple
- Hair adjustment (partial — not full)
- Eye-rolls (short, ≤0.5s)
- Gaze shift camera → off-camera → camera
- Light corner-smile after a phrase
- Lean toward camera (slow, controlled)

❌ Breaks lip-sync:
- Full head turns >45°
- Hand-over-mouth during speech
- Sharp camera approach (motion blur)
- Two characters speaking alternately in same shot (model confuses)

## Time-coding within one segment

Seedance accepts multi-beat prompts. For 8s segments — max 2-3 emotional beats:

```
0-3s: [emotion A] + [behavior A] + [mouthing line 1]
3-6s: [emotion B, transition from A] + [behavior B] + [mouthing line 2]
6-8s: [emotion C, resolution] + [final beat/gesture]
```

More than 3 beats per 8s — model smears, none reads.

## Audio reference — tagging multi-character

If supplying audio reference with multiple voices:

```
Audio: dual-character dialogue.
[speaker_1] = young Dutch woman, 22-25, casual tone, slight Amsterdam accent
[speaker_2] = young Dutch man, 24-27, neutral Randstad accent

Line attribution:
0-3s: [speaker_1] "Heb jij dit al gezien?"
3-6s: [speaker_2] "Wat dan?"
6-8s: [speaker_1] "Wacht, ik laat het zien."
```

Without tagging — model assigns first voice to first person in frame by default (often wrong).

## Pre-record audio with emotion baked in

Best results: record audio reference **first** (TTS with emotion or human voice-over with correct intonation), generate video with that audio **second**. Seedance lip-syncs better on ready emotional track than generating emotion + audio from scratch.

For NL/BE:
- ElevenLabs voices: Charlotte (NL female), Sara (BE Flemish female)
- TTS prompt: `[tone: conspiratorial, slight smile in voice]` before text
- For male NL voice: closest match is custom-trained or human VO

## Anti-AI-symmetry markers in Seedance prompt

To prevent avatar from reading as AI:

```
slight facial asymmetry, natural skin texture with small imperfections,
imperfect eyebrow shape, subtle front-camera lens distortion,
window-lit from camera-left, soft shadow under chin
```

Plus location-specific markers (see locations below).

## NL/BE-coded locations

What reads as "local" to Dutch viewers:

- **Home:** IKEA-styled apartment, white walls, plants, neutral tones — NOT American suburban living room
- **Street:** brick narrow streets (Amsterdam/Utrecht vibe), bike lanes visible, terraced houses
- **Cafe:** small Dutch cafe interior, wooden tables, large windows
- **Transport:** intercity train interior, NS-coded blue seats, OR bike POV

Avoid:
- ❌ Tropical / palm-tree locations (reads as scam-vibe)
- ❌ Mansion-luxury (not relatable)
- ❌ Generic US Starbucks

## Camera notes

| Move | When |
|---|---|
| Static | Hook (don't compete with face/words) |
| Subtle handheld | Problem (adds realism) |
| Slow push-in (5-8% over segment) | Setup deepening, building tension |
| Tilt to phone | Reveal (phone-tilt-up at fixed timecode) |
| Static + phone close to camera | Proof |
| Static + low slight push-in last 2s | CTA |

## Common prompt mistakes

❌ "She is happy and smiling brightly while explaining the product."
- Generic, doesn't lip-sync well, no behavior anchor

✅ "0-3s: controlled excitement, slight forward lean, mouthing: 'Het werkt zo'. 3-6s: understated authority, brief glance to phone screen and back, mouthing: 'je opent de bot, je tikt, je krijgt punten'. 6-8s: quiet satisfaction, soft corner-smile."
