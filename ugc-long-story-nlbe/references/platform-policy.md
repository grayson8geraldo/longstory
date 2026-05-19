# Platform Moderation Rules

Per-platform copy rules. Apply at script-writing time, not after.

## Facebook (cold + mid-funnel, NL/BE)

**Allowed:**
- Earnings claims if modest and framed as personal experience ("ik verdien", not "jij verdient gegarandeerd")
- Telegram bot mentions, deep links via prelander
- Crypto/coin terminology if framed as "points" or "rewards"

**Avoid:**
- "Guaranteed", "gegarandeerd", "100% zeker"
- Direct income promises in second person ("Jij verdient €100 per dag")
- Before/after weight or income screenshots without disclaimer
- "Free money" exact phrase

**Prelander requirement:** all Snell Coin / EarnTube / Nep Of Niet Facebook traffic goes through a prelander. Ad → prelander → Telegram bot. Direct ad → Telegram link gets flagged.

**Pixel events:** `ViewContent` on prelander load, `ClickButton` on CTA click, `Lead` on bot activation (via internal checker, not pixel-trackable directly).

**Budget note:** below ~€150/day produces unstable learning phase. Don't write scripts assuming low-budget test results are predictive.

**Selfie checkpoint flag:** affects 20+ farm accounts independently of browser environment. Account-level, not creative-level — but creative with strong financial claims accelerates flag risk.

---

## TikTok (cold, NL/BE)

**Avoid (auto-flag triggers):**
- Money / earnings language entirely: no "verdienen", "geld krijgen", "betaald worden"
- "Telegram" mentioned in caption (in voice/overlay it's tolerated, in caption it's flagged)
- Direct CTAs to external platforms in caption

**Reframe instead:**
- Money → "punten", "rewards", "extra"
- "Earn money" → "Doe mee aan de challenge", "Kijk wat er gebeurt"
- "Try this bot" → "Ik heb iets geks geprobeerd"

**Hook strategy for TikTok:**
- Curiosity gap (incomplete thought that needs the video to resolve)
- Challenge framing ("Ik heb 7 dagen X gedaan")
- Reaction format ("Mijn moeder zag dit en…")

**Pixel:** `ttq.track('ClickButton')` fires on prelander CTA. Real activations tracked via internal checker, not TikTok pixel.

**Caption template (TikTok):** keep ≤80 chars. Question + one emoji + no link. Link in bio or "link in profiel".

---

## Snapchat (cold, NL/BE)

**Critical rule:** domain content must match offer content. Snell Coin's crypto-sounding domain + dance creative got review-delayed. Solution: fitness/wellness white-page warming phase.

**Two-phase strategy for Snapchat:**
1. **Warm phase (3-7 days):** fitness / wellness content on the domain. Build review history.
2. **Live phase:** swap to actual offer after domain has clean review history.

Script-writing implication: Snapchat creative for Snell Coin should frame the coin as "reward points for fitness/wellness habits" during warm phase, not as a crypto/clicker game.

---

## Project × Platform matrix

|  | Facebook | TikTok | Snapchat |
|---|---|---|---|
| Snell Coin | ✓ confessional / unboxing | ✓ challenge framing only | ✓ fitness wrap, then swap |
| EarnTube | ✓ confessional | ⚠ no money language | — |
| Nep Of Niet | ✓ real-vs-fake | ✓ challenge ideal fit | — |

For platforms marked ⚠, the script needs more careful copy review. For —, this project isn't currently running on that platform.
