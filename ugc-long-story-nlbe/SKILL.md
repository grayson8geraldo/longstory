---
name: ugc-long-story-nlbe
description: Write long-form UGC video scripts (30-50 seconds) for Dutch/Flemish (NL/BE) cold and mid-funnel Facebook/TikTok/Snapchat traffic, structured as multi-segment Seedance 2.0 / Kling shoots with per-beat emotion tagging, sound-off text overlays, and Telegram-bot CTA flow (link below the video, never "search in Telegram"). Use this skill whenever the user asks for a UGC script, long story, UGC long story, многосекундный UGC, длинный UGC скрипт, сценарий UGC, NL/BE creative, Snell Coin / EarnTube / Nep Of Niet creative, или просит сделать видео 30s / 40s / 50s / multi-segment / multi-shot. Trigger this even if the user just says "напиши UGC", "напиши сценарий на 30 секунд", "сделай длинный ролик" — assume long-story 30-50s unless the user explicitly says otherwise. Trigger also for follow-ups like "сделай ещё один вариант", "перепиши hook", "поменяй финал" when a UGC script is already on the table.
---

# UGC Long-Story Scripts (30-50s, NL/BE)

This skill writes production-ready UGC video scripts for Tier 1 NL/BE Facebook, TikTok, and Snapchat traffic. Output is structured as a multi-segment shoot (4-6 Seedance 2.0 segments of 8s each, or 3-5 Kling segments of 10s), with per-beat emotion tags, on-screen text overlays for sound-off viewing, and a Telegram-bot CTA.

## When to use

Default to this skill for **anything** that's a UGC script over 15s. For sub-15s single-shot ads use a different (shorter) format.

Long-story formats this skill covers:
- **Confessional** — first-person "I tried X for 7 days" reveal
- **Myth-buster** — "iedereen denkt X, maar eigenlijk Y" pattern
- **Real vs. Fake** — comparison frame, especially for Nep Of Niet
- **Unboxing / proof-walkthrough** — opening + screen-record overlay
- **Tutorial / how-to** — step-by-step bot onboarding

If the user hasn't specified format, ask once. Don't ask twice.

## Output format

Every script is delivered as a single markdown table + per-segment block. Structure:

1. **One-line spec line at top:** `Project · Format · Duration · Platform · Avatar persona`
2. **Beat table** (Hook / Problem / Reveal / Proof / CTA) mapped to timecodes
3. **Per-segment blocks** in this exact shape:

```
SEGMENT N (0:00 – 0:08)
Visual: <camera framing + physical behavior during speech>
Emotion arc: <emotion 1> → <emotion 2>     (Seedance: name emotions, not expressions)
Audio (NL): "<spoken line in Dutch>"
On-screen text (sound-off): "<short hook overlay, ≤6 words>"
Seedance prompt notes: <lip-sync flags, camera move, light>
```

4. **Asset list** at the bottom: avatar reference, BGM mood, link target, prelander URL, expected pixel events.

Never deliver bare prose. Always the structured shape above.

## Beat structure by duration

Durations are tuned for Seedance 2.0 (default 8s) and Kling (default 10s). Pick the closest grid:

| Duration | Seedance segs | Kling segs | Beats |
|---|---|---|---|
| 30s | 4 × 8s (last clipped to 6s) | 3 × 10s | Hook → Problem → Reveal → CTA |
| 40s | 5 × 8s | 4 × 10s | Hook → Problem → Reveal → Proof → CTA |
| 50s | 6 × 8s (last clipped to 6s) | 5 × 10s | Hook → Problem → Reveal → Proof → Objection-handle → CTA |

Hook is **always segment 1** and **always ≤3 seconds of attention work**. If by 0:03 the viewer doesn't know what they're getting, you've lost cold traffic.

See `references/beat-structure.md` for what each beat needs to accomplish, with NL example lines per project.

## Hard rules (do not violate)

1. **Telegram CTA**: the script's last beat says "klik op de link hieronder" / "tik op de link onder de video". **Never** "zoek de bot in Telegram", "open Telegram en zoek", or any variant. Users follow the link below the video — they don't search. See `references/cta-patterns.md`.
2. **Sound-off overlays**: every segment must have an on-screen text overlay ≤6 words. Facebook auto-plays muted. Without overlays the script is broken.
3. **Per-beat emotion tags**: name the emotion (`tension`, `disbelief`, `authority`, `relief`, `mild irritation`, `quiet pride`), not the facial expression. Seedance 2.0 lip-sync survives explicit emotion names better than expression descriptions.
4. **Physical behavior during speech**: every segment includes one concrete physical beat (nod, glance off-camera, touches phone screen, leans in, brushes hair back). Static talking heads underperform.
5. **Anti-AI-symmetry markers** in avatar refs: asymmetric jewelry, off-center parting, one earring visible, slightly tilted phone angle. Tier 1 NL audiences pattern-match symmetry → AI → scroll. See `references/avatar-personas.md`.
6. **Language**: NL by default. Switch to Flemish-leaning vocabulary if the user says "BE-only" (use `je` more often, `zeker weten`, `kijk eens`). See `references/dutch-patterns.md`.
7. **No "free money" / "guaranteed earnings" language** on TikTok (auto-flag risk). For TikTok, reframe as challenge/curiosity. See `references/platform-policy.md`.

## Seedance 2.0 prompt construction

For each segment, after writing the script line, write a 1-2 sentence Seedance prompt suffix the user pastes into Higgsfield. Format:

```
[same avatar @image1] [camera framing] [physical behavior] [emotion 1] shifting to [emotion 2] over 8 seconds. Vertical 9:16. Front camera selfie style, daylight from window.
```

For multi-character segments (rare in UGC long-story but happens in real-vs-fake), tag who speaks what:
```
@image1 speaks first 4s (curious), @image2 responds last 4s (skeptical). Lip-sync only @image1's first line.
```

Pre-record audio with emotion baked in if the user is using the audio-ref workflow — vocal sync supports music video timing. See `references/seedance-prompting.md` for full prompt grammar.

## Project-specific defaults

The user runs these projects. Use the right defaults per project unless they say otherwise:

- **Snell Coin** (Telegram clicker game, NL/BE): avatar = casual NL early-20s, framing = bedroom/kitchen daylight, hook angle = "wat ik elke ochtend doe voor 10 minuten extra geld", CTA destination = clicker bot via prelander.
- **EarnTube** (video-rewards bot, NL/BE): avatar = NL mid-20s, framing = couch/sofa with phone visible, hook angle = "video's kijken en betaald worden — ik dacht ook dat het fake was", CTA = EarnTube bot via prelander.
- **Nep Of Niet** (real vs. AI game, NL/BE): avatar = NL late-teens to early-20s, framing = phone-in-hand selfie, hook angle = "kun jij zien wat AI is?", CTA = game bot via prelander. Format defaults to **real-vs-fake** for this project.

Full per-project hook banks live in `assets/hook-bank.md`. Full sample scripts in `assets/examples-by-project.md`.

## Workflow when invoked

1. Identify the project (Snell Coin / EarnTube / Nep Of Niet / other). If "other", ask for one-line product description.
2. Identify duration (30/40/50s). If unstated, default to 40s — best balance of completion rate and message density.
3. Identify format (confessional / myth-buster / real-vs-fake / unboxing / tutorial). If unstated, default to confessional.
4. Identify platform (Facebook / TikTok / Snapchat). If unstated, default to Facebook. This affects copy moderation per `references/platform-policy.md`.
5. Load `references/beat-structure.md` for the target duration grid.
6. Load `assets/examples-by-project.md` for the project's hook bank.
7. Write the script using the output format above.
8. End with a one-line "next steps" pointer: Seedance generation order, what to record in audio-ref, which prelander HTML to point the link at.

## What "good" looks like

- Hook reads in <3s and contains a concrete number or named claim, not abstract benefit.
- Each segment's emotion shifts (not flat).
- Overlays would carry the message even with audio off.
- CTA is unambiguous and survives Facebook policy review.
- If you read all segments back-to-back as plain prose, it sounds like one continuous monologue, not 5 disconnected lines.

## References

- `references/beat-structure.md` — per-duration grids (30/40/50s), what each beat must accomplish, NL example lines
- `references/platform-policy.md` — Facebook / TikTok / Snapchat moderation rules per project type
- `references/avatar-personas.md` — NL/BE avatar profiles with anti-AI-symmetry markers and Soul 2.0 training notes
- `references/cta-patterns.md` — allowed/forbidden Telegram-bot CTA phrases, gesture+overlay sync, retargeting framings
- `assets/examples-by-project.md` — full sample scripts for Snell Coin, EarnTube, Nep Of Niet, plus hook bank per project
- `assets/template.md` — blank script skeleton to copy from
