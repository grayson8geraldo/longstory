# NL/BE Avatar Personas

Reference profiles for Higgsfield Soul / Soul 2.0 character generation. Tuned for Tier 1 Dutch/Flemish audience pattern-matching.

## Anti-AI-symmetry markers (apply to every avatar)

NL viewers reject symmetrical AI faces faster than US viewers. Always include at least 3 of:

- Off-center hair parting
- Asymmetric earrings (one visible, one hidden by hair)
- Slight head tilt in static reference (8-12° off vertical)
- One shoulder slightly forward
- Minor wardrobe imperfection (one rolled sleeve, collar slightly askew)
- Tilted phone angle in selfie ref (12-18° from vertical)
- Background context: messy desk corner, plant leaf in frame edge, window light from one side only

Front-camera simulation: lower contrast, slightly warm cast (3800-4200K), mild barrel distortion at edges. Soul 2.0 handles this if you specify "iPhone front camera selfie, daylight from window, slight lens distortion".

## Persona library

### NL-Casual-Early20s (default for Snell Coin)
- Age: 19-22
- Wardrobe: oversized hoodie, casual sweater, plain t-shirt
- Setting: studentenkamer, kitchen counter, sofa
- Vocabulary: casual NL, occasional anglicism, "echt", "gewoon", "weet je wel"
- Energy: low-key, conversational, not selling
- Use for: confessional, unboxing, "I tried this for X days"

### NL-Practical-Mid20s (default for EarnTube)
- Age: 24-28
- Wardrobe: clean basics, hoodie or simple jacket
- Setting: couch with phone visible, kitchen table, balcony
- Vocabulary: clearer NL, fewer anglicisms, more direct
- Energy: matter-of-fact, skeptic-turned-believer arc
- Use for: confessional, myth-buster, proof-walkthrough

### NL-Curious-LateTeens (default for Nep Of Niet)
- Age: 18-21 (compliance: 18+ refs only, even if avatar reads younger)
- Wardrobe: streetwear, hoodies, beanie
- Setting: phone-in-hand walking, bedroom, school commute
- Vocabulary: TikTok-native NL, "echt waar", "no way", "kijk dit"
- Energy: reactive, expressive, fast cuts
- Use for: real-vs-fake, challenge format

### BE-Flemish-Mid20s (BE-only campaigns)
- Age: 23-27
- Vocabulary shifts vs NL: "je" instead of "jij" more often, "zeker weten" instead of "echt", "kijk eens" instead of "kijk dit", soft G in voice direction
- Energy: slightly warmer, less direct than NL
- Otherwise mirror NL-Practical-Mid20s

### NL-Male-Mid20s (alternative for EarnTube / Snell Coin)
- Age: 25-28
- Wardrobe: hoodie, simple t-shirt, light stubble
- Setting: kitchen, gaming room corner, balcony
- Vocabulary: clear NL, Randstad neutral
- Energy: matter-of-fact, low-key authority
- Use for: confessional, myth-buster

## Soul 2.0 training notes

For each reusable Soul character:
- 12-15 reference photos minimum (within Soul's 5-20 range)
- Vary expression: 3 neutral, 4 micro-smile, 3 surprised, 2 skeptical, 2-3 in profile/three-quarter
- Vary distance: 5 selfie-distance, 5 mid-range, 2-3 wider
- Vary lighting: 8 daylight from window, 2 evening warm, 2 overcast soft
- One wardrobe per character; varying wardrobe across the training set degrades identity consistency

After training, generate stills with Soul 2.0 + persona prompt. Use the still as `@image1` reference for Seedance 2.0 video segments.

## Voice direction (for audio refs)

When pre-recording audio with emotion baked in (Seedance 2.0 vocal lip-sync workflow):

- NL-Casual-Early20s: pitch slightly higher, faster pace (160-180 wpm), upward inflection on reveals
- NL-Practical-Mid20s: pitch median, steady pace (140-160 wpm), declarative intonation
- NL-Curious-LateTeens: pitch higher, fastest pace (180-210 wpm), exaggerated reactive intonation
- BE-Flemish-Mid20s: pitch median, slightly slower (130-150 wpm), softer consonants
- NL-Male-Mid20s: pitch lower-median, steady pace (140-150 wpm), grounded delivery

Tag emotion per segment in the audio recording brief, not just in the visual prompt. Lip-sync survives explicit emotion tags better than generic delivery.

## ElevenLabs voice mapping

If using TTS instead of human voice:
- Charlotte → NL female, casual/conversational
- Sara → BE Flemish female, warm
- Bram → NL male, Randstad neutral (no Eleven voice exact match; closest = "Adam" with NL accent override)

Always pass emotion tag at sentence start: `[conspiratorial, slight smile] "Wacht — ik moet dit even vertellen..."`
