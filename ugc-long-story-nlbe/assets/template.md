# Blank Script Template

Copy this skeleton and fill in. Use 40s grid as default.

---

**Spec:** [Project] · [Format] · [Duration]s · [Platform] · [Avatar persona]

| Beat | Time | Segment |
|---|---|---|
| Hook | 0:00–0:03 | 1 |
| Problem | 0:03–0:16 | 1-2 |
| Reveal | 0:16–0:24 | 3 |
| Proof | 0:24–0:32 | 4 |
| CTA | 0:32–0:40 | 5 |

---

### SEGMENT 1 (0:00–0:08) — HOOK
**Visual:** [setting + framing + one physical beat with timecode]
**Emotion arc:** [emotion 1] → [emotion 2]
**Audio (NL):** "[Dutch line — concrete, ≤2 sentences]"
**On-screen text:** "[≤6 words sound-off overlay]"
**Seedance prompt notes:** @image1 [framing], [physical beat at timecode], [emotion 1] shifting to [emotion 2] over 8s. Vertical 9:16, daylight from window.

---

### SEGMENT 2 (0:08–0:16) — PROBLEM
**Visual:** [setting + framing + one physical beat]
**Emotion arc:** [emotion 1] → [emotion 2]
**Audio (NL):** "[Problem framing in 1-2 sentences]"
**On-screen text:** "[≤6 words]"
**Seedance prompt notes:** [same avatar marker], [posture or framing shift from Seg 1], [emotions]. Lip-sync full.

---

### SEGMENT 3 (0:16–0:24) — REVEAL
**Visual:** [framing change — typically lean-in, phone-tilt to reveal screen]
**Emotion arc:** [emotion 1] → [emotion 2]
**Audio (NL):** "[Concrete reveal — what the thing IS, what action, what they get back]"
**On-screen text:** "[≤6 words naming the category]"
**Seedance prompt notes:** [framing], phone-tilt motion at [timecode], [emotions]. Lip-sync full.

---

### SEGMENT 4 (0:24–0:32) — PROOF
**Visual:** [phone-in-hand close-up OR screen-record overlay placeholder]
**Emotion arc:** [emotion 1] → [emotion 2]
**Audio (NL):** "[Minimal VO — let visual carry]"
**On-screen text:** "[≤6 words — usually a number or named claim]"
**Seedance prompt notes:** Tight phone-in-hand framing. Screen-record overlay (CapCut) replaces phone screen in post. Lip-sync continues on avatar face partially in frame.

---

### SEGMENT 5 (0:32–0:40) — CTA
**Visual:** Back to selfie framing. Finger-point-down gesture at [0:36].
**Emotion arc:** warm directness → invitation
**Audio (NL):** "De link staat onder deze video. [Optional: 'Het opent vanzelf in Telegram.'] [Optional low-commitment ask.]"
**On-screen text:** "👇 Link hieronder"
**Seedance prompt notes:** @image1 selfie framing, finger-point-down at 0:36, soft smile final 1s. Lip-sync full.

---

**Assets:**
- Avatar: [Soul character name and persona ID]
- BGM: [mood + LUFS target]
- Link: [prelander URL]
- Pixel events: ViewContent (prelander), ClickButton (CTA tap)
- Next steps: [Seedance generation order, audio-ref recording brief, prelander to point at]

---

## 30s variant (clipped grid)

```
0:00–0:03  Hook
0:03–0:08  Hook → problem
0:08–0:16  Problem
0:16–0:24  Reveal (with embedded proof — phone tilt at 0:20)
0:24–0:30  CTA (6s clip)
```

Use 4 Seedance segments; trim Seg 4 to 6s in render.

## 50s variant (extended grid)

```
0:00–0:03  Hook
0:03–0:08  Hook → problem
0:08–0:16  Problem
0:16–0:24  Reveal
0:24–0:32  Proof
0:32–0:40  Objection-handle
0:40–0:50  CTA (10s, render 6s used)
```

Insert Objection-handle as Segment 5 (between Proof and CTA). Common objection-handle lines:
- "Je hoeft niks te downloaden of betalen."
- "Geen kosten. Geen account aanmaken. Niks."
- "Werkt op iPhone en Android, geen aparte app nodig."

## Quick checklist before shipping

- [ ] Hook lands a concrete claim in first 3 seconds
- [ ] Every segment has an on-screen text overlay (sound-off readable)
- [ ] Each segment has one named physical behavior with timecode
- [ ] Reveal beat names the thing concretely (Telegram-spel, video-rewards bot, AI-game)
- [ ] Proof beat has a visible balance/score/notification
- [ ] CTA says "link hieronder/onder de video", **never** "zoek in Telegram"
- [ ] No "guaranteed earnings" / "100% zeker" language anywhere
- [ ] If TikTok: no "verdienen / geld" — reframed as challenge/curiosity
- [ ] All segments lip-sync, emotions named (not expressions)
- [ ] Anti-AI-symmetry markers in avatar refs
