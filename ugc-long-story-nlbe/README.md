# ugc-long-story-nlbe

Claude Code skill для написания long-form UGC сценариев (30-50с) под NL/BE performance marketing (Snell Coin, EarnTube, Nep Of Niet, и аналогичные Telegram-bot офферы).

## Структура

```
ugc-long-story-nlbe/
├── SKILL.md                       ← главные инструкции
├── README.md                      ← этот файл
├── references/
│   ├── beat-structure.md          ← 30/40/50с гриды, что делает каждый бит
│   ├── avatar-personas.md         ← NL/BE аватары, anti-AI-symmetry markers
│   ├── platform-policy.md         ← FB/TikTok/Snapchat moderation правила
│   ├── seedance-prompting.md      ← шаблоны промптов под Seedance 2.0
│   ├── dutch-patterns.md          ← NL/BE фразы, sound-off overlays
│   └── cta-patterns.md            ← Telegram bot CTA правила (link-below)
└── assets/
    ├── template.md                ← blank skeleton для копирования
    ├── examples-by-project.md     ← готовые сценарии Snell Coin / EarnTube / Nep Of Niet
    └── hook-bank.md               ← банки хуков по проектам
```

## Установка

```bash
mkdir -p ~/.claude/skills
cp -r ugc-long-story-nlbe ~/.claude/skills/
# Перезапустить Claude Code
```

Или project-local:
```bash
mkdir -p .claude/skills
cp -r ugc-long-story-nlbe .claude/skills/
```

## Проверка

В Claude Code:
```
> напиши UGC сценарий на 40 секунд для Snell Coin под FB
```

Должен автоматически подтянуть скилл и выдать структурированный сценарий с тайм-кодами, Seedance промптами и Dutch overlays.

## Триггеры

- "UGC сценарий", "UGC script", "long story", "лонг сторис"
- "30 секунд видео", "40 секунд", "50 секунд", "30-50s"
- "Seedance scenario", "Higgsfield script"
- "Snell Coin script", "EarnTube creative", "Nep Of Niet"
- "Dutch UGC", "NL/BE creative"
- "напиши UGC", "сделай длинный ролик"
- Follow-ups: "сделай ещё один вариант", "перепиши hook", "поменяй финал"

## Что покрывает

- ✅ Long-form 30-50с UGC под NL/BE
- ✅ Seedance 2.0 (4-6 сегментов × 8с) и Kling (3-5 × 10с)
- ✅ Sound-off text overlays для FB
- ✅ TikTok-safe lexicon (без financial wording)
- ✅ Telegram bot CTA (link-below правило)
- ✅ Per-beat emotion tagging (Seedance-friendly)
- ✅ Anti-AI-symmetry avatar markers
- ✅ Confessional / Myth-buster / Real-vs-fake / Unboxing / Tutorial форматы

## Что НЕ покрывает

- ❌ Short-form 6-8с single-shot (нужен отдельный skill)
- ❌ Английский / другие языки кроме NL/BE
- ❌ Российский рынок / инфобиз
- ❌ E-commerce / dropshipping creative
- ❌ B2B / SaaS

## Кастомизация под новые офферы

Чтобы добавить новый оффер:

1. Открой `SKILL.md`, добавь его в Project-specific defaults
2. Добавь пример в `assets/examples-by-project.md` следуя шаблону
3. Добавь хуки в `assets/hook-bank.md`
4. Если есть offer-specific lexicon → `references/dutch-patterns.md`

## Совместимость

- ✅ Claude Code (CLI) — основная цель
- ✅ Claude API через plugin marketplace
- ❌ Claude.ai web/mobile — скиллы не загружаются
- ⚠️ Cowork — должно работать, но не тестировалось

## Версия

v1.0 — based on production кейсах Snell Coin, EarnTube, Nep Of Niet (Q1-Q2 NL/BE campaigns).
