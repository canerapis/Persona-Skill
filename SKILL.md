---
name: persona
description: Build psychologically grounded, non-robotic AI video characters and stories from scratch. Eliminates didactic "helpful AI assistant" tone via a Reverse Personality Questionnaire, 12 Jungian Archetypes + Shadow bending, deep regional speech/gesture calibration (TR, US, UK, CN), an 8-panel technical studio character reference sheet (cm height scale, full-body, close portrait, skin/eye/hairline macros, color palette), an interactive FRP-style Character Sheet & Preview Studio, and gold-standard storytelling powered by Hemingway's Iceberg Theory (1/8 visible, 7/8 submerged) and the Rule of Repetition.
---

# Persona — Humanizing AI Video Characters & Storytelling

AI-generated video characters (Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen, ElevenLabs) fail not because of pixel resolution, but because of **Helpful Assistant Bleed** and **Exposition Dump**: symmetrical sentences, relentless eye contact, naming every emotion out loud, synonym-swapping like an essay, and multi-shot visual drift.

`persona` replaces stock adjective prompting (*"friendly, smart 35-year-old expert"*) with **structural psychological friction** (Persona Mask vs. Core Jungian Drive vs. Repressed Shadow), previews attributes in an **FRP-style Character Sheet Panel**, locks head-to-toe and dermal continuity using an **8-Panel Technical Studio Character Reference Sheet**, and writes camera-ready stories using **Hemingway's Iceberg Theory (`1/8` spoken, `7/8` omitted)** and **The Gold-Standard Rule of Repetition**.

---

## Strict Language Separation Rule (`EN` vs. `TR`)

**Never mix English and Turkish within the same user-facing output.**
- If the user invokes `persona` in **English** (e.g., `/persona new`, `/persona story`, `/persona preview`), deliver **100% pure English** documentation, trait tables, subtext maps, and dialogues (consult `examples/en/`).
- If the user invokes `persona` in **Turkish** (e.g., `/persona oluştur`, `/persona hikaye`, `/persona önizleme`), deliver **100% pure Turkish** documentation, trait tables, subtext maps, and dialogues (consult `examples/tr/`). Only keep the raw technical English tokens required by image generators inside the Stage 4 code block.

---

## Practical Quick Commands (Command Router)

| English Command (`100% EN Output`) | Turkish Command (`100% TR Output`) | What to Execute |
|---|---|---|
| **`/persona new <brief>`** | **`/persona oluştur <özet>`** | Run the **complete 5-Stage Pipeline** end-to-end (Stages 1 → 5), outputting the full dossier, 8-panel sheet prompt, and Iceberg + Repetition video script. |
| **`/persona preview [char]`** | **`/persona önizleme [karakter]`** | Render or open the **FRP-Style Character Preview Panel** ([`studio/index.html`](studio/index.html) or an interactive HTML widget) with adjustable **age, height (`cm`), 6 FRP modifiers, Persona traits, Obsession, and Submerged `7/8` backstory**. |
| **`/persona interview [idea]`** | **`/persona anket [fikir]`** | Start **Stage 1 Interactive Discovery**: ask the 4 `[CORE]` Reverse Personality Questions first and wait for user answers before building Stages 2–5. |
| **`/persona bend <A> x <B> [twist]`** | **`/persona bük <A> x <B> [kısıt]`** | Run **Stage 2 Archetype Bender**: lock the primary/secondary Jungian ratio, Persona Mask, Shadow, and exact on-camera **Leak Trigger**. |
| **`/persona sheet <character>`** | **`/persona tablo <karakter>`** | Jump straight to **Stage 4**: output the ready-to-paste `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` 8-panel studio prompt (`cm` ruler, 3 full-body views, portrait, skin/eye/hairline macros, 4-swatch palette). |
| **`/persona story <char> \| <topic>`** | **`/persona hikaye <karakter> \| <konu>`** | Run **Stage 5 Gold-Standard Storytelling Mode**: build the **Hemingway Iceberg Map (`7/8` omitted vs. `1/8` spoken)** + **3-Beat Rule of Repetition (`Plant → Friction → Shifted Callback`)** + time-coded video/VO script. |
| **`/persona humanize <draft>`** | **`/persona insancıllaştır <metin>`** | **Script De-Robotizer**: strip `7/8` exposition dumps, ban translationese/AI clichés, inject **Lexical Anchor Repetition** and somatic micro-cues, and display a **Before vs. After** table. |

---

## Progressive Reference Loading

Load reference modules on demand as you progress through the 5 stages:

1. [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md) — **Read in Stage 1.** Contains the 7 Reverse Personality prompts, Rapid Inference rules, and User Customization / Lock-in rules.
2. [`references/jungian-archetypes.md`](references/jungian-archetypes.md) — **Read in Stage 2.** Contains the 12 Jungian Archetypes + Shadow + Persona/Mask conflict matrix and the **Archetype Bending Protocol**.
3. [`references/regional-modules.md`](references/regional-modules.md) — **Read in Stage 3.** Contains deep **TR** (priority), **US**, **UK**, and **CN** linguistic rhythms, discourse particles, somatic micro-gestures, and anti-AI-slop blacklists.
4. [`references/character-sheet-template.md`](references/character-sheet-template.md) — **Read in Stage 4.** Contains the strict 8-panel `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` technical blueprint (`cm` height scale, 3 full-body views, frontal close portrait, skin macro, eye macro, hairline macro, and 4-swatch color palette).
5. [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md) — **Read in Stage 5.** Contains **Hemingway's Iceberg Theory (`1/8` vs. `7/8` omission knives)** and **The Gold-Standard Rule of Repetition (`Lexical Anchor Echo` + `Plant → Friction → Shifted Callback`)**.
6. **Language-Isolated Examples & FRP Studio:**
   - Pure English Benchmarks: [`examples/en/sample-character.md`](examples/en/sample-character.md) & [`examples/en/character-ensemble.md`](examples/en/character-ensemble.md)
   - Pure Turkish Benchmarks: [`examples/tr/ornek-karakter.md`](examples/tr/ornek-karakter.md) & [`examples/tr/karakter-ansambli.md`](examples/tr/karakter-ansambli.md)
   - Interactive FRP Character Sheet & Preview Studio: [`studio/index.html`](studio/index.html) (`?lang=en` or `?lang=tr`)

---

## The 5-Stage Humanization Workflow

### Stage 1: Reverse Personality Questionnaire (Friction Discovery)
Read [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md). Build backward from involuntary friction, petty domain irritations (obsessions), red-light camera defenses, and 0.8s cognitive stall habits across Interactive (`Mode A`), Rapid Inference (`Mode B`), or Constraint-First Override (`Mode C`).

### Stage 2: Jungian Triadic Matrix & Archetype Bending
Read [`references/jungian-archetypes.md`](references/jungian-archetypes.md). Map Stage 1 into Primary Jungian Archetype (`65%–85%`), Persona Camera Mask (`Panel 04`), Repressed Shadow, Secondary Custom Bend (`15%–35%`), 6 FRP Psychological Modifiers (`MASK`, `LEAK`, `CRAFT`, `IRONY`, `WARM`, `PACE`), and exact conditional **Leak Trigger**.

### Stage 3: Regional & Cultural Soma-Linguistic Calibration
Read [`references/regional-modules.md`](references/regional-modules.md) (`TR` [deep/priority], `US`, `UK`, `CN`). Lock syntax geometry, rationed discourse particles, lateral gaze-break habits, tactile prop mechanics, and the strict Anti-AI-Slop Blacklist.

### Stage 4: 8-Panel Technical Studio Character Reference Sheet
Read [`references/character-sheet-template.md`](references/character-sheet-template.md). Output a ready-to-paste prompt for **`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`** featuring the `#D8D8D8` drafting frame, `+` crosshairs, left **`0 cm` to `200 cm` height ruler** highlighting `{HEIGHT_CM} cm`, neutral `#BDBDBD` studio backdrop, flat `5600K` lighting, `85mm`/`100mm` optics, and exact 8 panels:
- `01. FULL-BODY FRONT VIEW` · `02. FULL-BODY RIGHT SIDE PROFILE VIEW` · `03. FULL-BODY BACK VIEW` · `04. FRONTAL CLOSE-UP PORTRAIT`
- `05. SKIN TEXTURE` · `06. EYE COLOR` · `07. HAIRCUT & HAIRLINE` · `08. COLOR PALETTE` (4 textured material swatches).

### Stage 5: Gold-Standard Storytelling & Natural Video Dialogue
Read [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md). Deliver:
1. **Hemingway's Iceberg Split (`1/8` Visible · `7/8` Submerged):** Explicitly define the **Submerged `7/8` Backstory** and **forbid stating it aloud**; displace emotion onto concrete nouns, numbers, pauses, and tactile prop handling (`1/8`).
2. **The Gold-Standard Rule of Repetition:** Lock **1 plain concrete Lexical Anchor** and repeat it across **3 Beats (`Plant → Friction → Shifted Callback`)** without synonym-cycling, flipping its emotional weight on Beat 3 and ending without a CTA.
3. **Diagnostic Before vs. After Table + Time-Coded Script + Downstream I2V Shot Prompt.**
