# Beat Structure Reference

What each beat needs to accomplish in a UGC long-story script, with concrete NL example lines per project.

## The 5 canonical beats

| Beat | Function | Duration share | Failure mode |
|---|---|---|---|
| Hook | Stop the scroll | 5-10% of total | Vague benefit, no concrete claim, audio starts soft |
| Problem | Make it about the viewer | 25-35% | Generic complaint, not relatable, no emotion |
| Reveal | Resolve the curiosity gap | 20-30% | Abstract — doesn't show the mechanism |
| Proof | Make the reveal believable | 15-20% | No visible evidence (balance screen, count, screenshot) |
| Objection-handle | (50s only) Address the obvious doubt | 10-15% | Overexplaining, sounds defensive |
| CTA | Tell them exactly what to tap | 10-15% | "Search the bot in Telegram" (banned), or vague |

## 30s grid (4 Seedance segs, last 6s)

```
0:00–0:03  Hook line                          [Seg 1]
0:03–0:08  Hook continuation / setup tease    [Seg 1]
0:08–0:16  Problem framing                    [Seg 2]
0:16–0:24  Reveal — what it actually is       [Seg 3]
0:24–0:30  CTA + link-below gesture           [Seg 4, 6s clip]
```

No standalone Proof beat at 30s — Reveal segment carries visual proof (phone tilt showing balance, screen-record overlay) simultaneously.

## 40s grid (5 Seedance segs)

```
0:00–0:03  Hook line                          [Seg 1]
0:03–0:08  Hook → problem bridge              [Seg 1]
0:08–0:16  Problem deepening                  [Seg 2]
0:16–0:24  Reveal — name the thing            [Seg 3]
0:24–0:32  Proof — show the result            [Seg 4]
0:32–0:40  CTA + link gesture                 [Seg 5]
```

This is the default. Most NL/BE traffic on Facebook converts best at 40s with this grid.

## 50s grid (6 Seedance segs, last 6s)

```
0:00–0:03  Hook line                          [Seg 1]
0:03–0:08  Hook continuation                  [Seg 1]
0:08–0:16  Problem framing                    [Seg 2]
0:16–0:24  Reveal — what it is                [Seg 3]
0:24–0:32  Proof — visible evidence           [Seg 4]
0:32–0:40  Objection-handle ("no download")   [Seg 5]
0:40–0:50  CTA + link gesture                 [Seg 6, 10s but render 6s used]
```

Objection-handle slot exists because: at 50s, the viewer who's still watching has decided this is interesting AND is now suspicious. The 5th beat names and resolves the obvious doubt before CTA.

## Hook construction rules

A good hook does at least 2 of these in the first 3 seconds:
1. Names a concrete number (€/days/times)
2. Names a relatable counter-position ("Mijn moeder denkt dat ik gek ben")
3. Asks a binary question the viewer wants to answer ("Kun jij zien wat AI is?")
4. Makes a counter-intuitive claim ("Ik dacht ook dat dit fake was")

Avoid:
- "Hi guys" / "Hey people" / generic greetings
- Generic benefit statements ("Verdien geld online")
- Question hooks with no implied answer ("Wat denk jij?" alone)

## Problem beat construction

Must answer: "Why does the viewer care?" — the **felt** problem in the viewer's life, not the abstract problem the offer solves.

NL Tier 1 frames that work:
- No time for a side job
- Skepticism toward earn-online apps (every other one was scam)
- Wanting passive/low-effort income
- Curiosity about AI / tech / new tools (Nep Of Niet specifically)

Avoid: "Bills are expensive" (too American), "Need money fast" (desperation), generic "I was bored".

## Reveal beat construction

Must be **concrete**. Viewer should leave knowing:
1. What category of thing it is (Telegram game, video-rewards bot, AI-detection game)
2. The literal action they will take (tikken, video's kijken, raden)
3. What they get back (points/punten, money, score)

Bad: "Het is een nieuwe manier om geld te verdienen." (vague)
Good: "Het is een Telegram-spel waar je op een knop tikt en punten verdient. Punten worden uitbetaald."

## Proof beat construction

Visual, not verbal. VO during proof should be minimal — let the screen carry it.

Standard proof types:
- Phone tilt showing balance screen (most common)
- Screen-record overlay in post (CapCut, replace phone screen)
- Notification popup with payout amount
- Side-by-side: yesterday's balance vs today's

For Nep Of Niet: proof = score screen showing right/wrong answers, not money.

## CTA beat construction

Always says one variant of:
- "Klik op de link hieronder."
- "Tik op de link onder de video."
- "De link staat onder deze video."

Plus a gesture: avatar finger-points-down at 0:36 / 0:43 / etc.

Optional add-ons:
- "Het opent vanzelf in Telegram." (removes friction)
- "Werkt op iPhone en Android." (removes device concern)
- "Probeer het [X minuten] — meer kost het niet." (low-commitment ask)

NEVER:
- "Zoek de bot in Telegram"
- "Open Telegram en typ @[botname]"
- "Stuur ons een DM"
- "Volg ons account"

## Emotion arc per beat (Seedance 2.0 naming)

Seedance lip-sync survives explicit emotion words better than facial-expression descriptions. Always name the emotion.

| Beat | Emotion (start) | Emotion (end) |
|---|---|---|
| Hook | mild conspiracy / curiosity / challenge | casual confidence |
| Problem | mild irritation / disbelief | resigned amusement / resolve |
| Reveal | quiet pride / soft authority | conspiratorial warmth |
| Proof | calm authority | understated satisfaction |
| Objection-handle | gentle directness | reassurance |
| CTA | warm directness | invitation |

Do not name expressions ("smiling", "eyebrows raised"). Name the internal state — Seedance handles the rendering.

## Physical behavior per beat

Every segment must include one concrete physical beat with a specific timecode.

| Beat | Suggested behaviors |
|---|---|
| Hook | brush hair behind ear, head tilt, micro-shrug |
| Problem | glance off-camera, lean back, slight headshake |
| Reveal | lean toward camera, phone-tilt-up gesture, hand-up explanatory |
| Proof | hold phone closer, scroll thumb visible, look down then up at camera |
| CTA | finger-point-down, gentle nod, soft smile last 1s |

These survive Seedance 2.0 lip-sync. Avoid: hand-over-mouth, head turns >45°, walking out of frame.

## Hold-rate checkpoints

Where viewers typically drop off, and the fix:

| Second | Common dropoff cause | Fix |
|---|---|---|
| 1-3s | Hook doesn't grab | Stronger visual + audio jolt, concrete number in line 1 |
| 8-10s | Setup drags | Compress problem beat, get to reveal faster |
| 15-18s | Reveal too abstract | Name the category + action + reward concretely |
| 25-28s | No visible proof, feels fake | Insert balance screen / score / payout screen |
| 35-40s | CTA unclear | "Link onder de video" — literally just that, plus the gesture |
