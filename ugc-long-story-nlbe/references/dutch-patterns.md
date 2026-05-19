# Dutch / Flemish Language Patterns for UGC

## Hook phrases (sound-off friendly, ≤6 words)

### NL (Netherlands)
- "Wacht — moet je dit zien"
- "Joh, ik zweer het je"
- "Echt waar, dit kan niet"
- "Serieus? Ik dacht dat dit fake was"
- "Niemand vertelt je dit"
- "Kijk wat ik net ontdekt heb"
- "Dit had ik niet verwacht"
- "Mijn vriendin ging me uitlachen"
- "Probeer dit eens, ik dacht het ook niet"

### BE (Flanders)
- "Amai, kijk hier eens"
- "Seg, wist je dit?"
- "Allee, dit kan toch niet"
- "Ik geloofde het ook niet, maar..."
- "Mijn lief zei dat dit niet bestond"

### Universal NL+BE
- "Wacht..."
- "Moet je horen"
- "Let op, dit is belangrijk"
- "Ik ga je iets laten zien"
- "Dit is écht"

## Setup / Problem phrases

- "Iedereen denkt dat..." (everyone thinks that...)
- "Ik dacht ook dat..." (I also thought that...)
- "Mijn vrienden lachten me uit, maar..." (my friends laughed, but...)
- "Een paar weken geleden..." (a few weeks ago...)
- "Het probleem is dat..." (the problem is that...)
- "Niemand vertelt je dat..." (nobody tells you that...)

## Reveal phrases

- "Maar toen ontdekte ik..." (but then I discovered...)
- "Tot ik dit zag..." (until I saw this...)
- "Het werkt zo:" (works like this:)
- "Hier is het geheim:" (here's the secret:)
- "Wat ze niet zeggen is..." (what they don't say is...)
- "Het echte verhaal is..." (the real story is...)

## Proof phrases

- "Kijk, hier is mijn saldo" (look, here's my balance)
- "Dit is wat ik tot nu toe heb" (this is what I have so far)
- "Geen photoshop, gewoon screenshot" (no photoshop, just screenshot)
- "Ik laat het je zien" (I'll show you)
- "Bewijs is in de app" (proof is in the app)

## Objection-handle phrases (50s scripts)

- "Je hoeft niks te downloaden of betalen"
- "Geen kosten. Geen account aanmaken. Niks."
- "Werkt op iPhone en Android, geen aparte app nodig"
- "Geen creditcard, geen gegevens vooraf"
- "Ik dacht ook dat er een addertje onder zat — er is geen"

## CTA phrases (Telegram bot — link, NOT search)

### Soft / casual
- "De link staat hieronder, gewoon tikken"
- "Klik op het linkje onder deze video"
- "Tik op de link, neemt 2 seconden"
- "Probeer het zelf — link onderaan"
- "Onder deze video staat een link, daar begint het"

### Low-key urgency
- "Link werkt nog, probeer het nu"
- "Voordat het uitkomt — link hieronder"

### TikTok-safe (no financial wording)
- "Link in bio voor de challenge"
- "Tik op het profiel, link staat er"
- "Wil je het testen? Link onder de video"

### NEVER
- ❌ "Open Telegram en zoek..."
- ❌ "Download Telegram en typ..."
- ❌ "Voeg @[botname] toe in Telegram"
- ❌ "Zoek naar [bot] op Telegram"

## TikTok moderation — replacement table

| ❌ Forbidden | ✅ Replacement |
|---|---|
| verdien geld | doe mee aan de challenge |
| krijg cash | krijg toegang |
| gratis geld | gratis test |
| uitbetaling | je krijgt iets terug |
| €100 per dag | dit is wat er gebeurde |
| snel rijk worden | snel iets nieuws leren |
| crypto winsten | nieuwe app testen |
| beleg in... | probeer dit eens |

## Sound-off text overlay rules

1. **Length:** ≤6 words per overlay
2. **Font:** Sans-serif bold (Inter, Helvetica Bold, TikTok Sans)
3. **Contrast:** white text + black stroke 2-3px OR dark semi-transparent background box
4. **Position:** middle-third, NOT top (UI mute icon), NOT bottom (caption bar blocks)
5. **Timing:** appears at beat start, holds 1.5-2.5s, removed BEFORE segment change
6. **Emotional consistency:** overlay matches VO emotion, doesn't contradict

### Overlay examples by beat

- Hook: "Wacht..." | "Niemand zegt dit"
- Setup: "Ik dacht ook dat het fake was"
- Reveal: "Maar toen..." | "Het werkt zo:"
- Proof: "€47 in 3 dagen" (FB only) / "Dit is echt" (TikTok safe)
- CTA: "👇 Link" | "👇 Probeer het"

## Pronunciation / accent notes for TTS

- **Standaardnederlands (NL standard):** Charlotte (ElevenLabs), Lotte (PlayHT)
- **Amsterdams accent:** add `[slight Amsterdam street tone]` to prompt
- **Vlaams (BE):** Sara (ElevenLabs), tag `[soft Flemish, Antwerpen-Brabant]`
- **Avoid:** Surinaams accent (not cold-audience friendly), Limburgs (too regional)

## BE vocabulary deltas vs NL

When BE-only audience:
- "jij" → often "je" (softer)
- "echt" → often "zeker weten"
- "kijk dit" → "kijk eens"
- "geweldig" → "tof" or "plezant"
- "lekker" → "leuk" (less food-coded)
- Soft G (gutter G replaced with softer voiced fricative)

For mixed NL+BE traffic, default to NL — most BE viewers understand standard NL fine; pure NL doesn't read as "wrong" in BE the way pure BE reads as "regional" in NL.
