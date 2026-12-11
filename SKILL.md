---
name: persona
description: Build psychologically grounded, non-robotic AI video characters and stories from scratch. Eliminates didactic "helpful AI assistant" tone via a Reverse Personality Questionnaire, 12 Jungian Archetypes + Shadow bending, deep regional speech/gesture calibration (TR, US, UK, CN), an 8-panel technical studio character reference sheet (cm height scale, full-body, close portrait, skin/eye/hairline macros, color palette), a 14-question character-test workshop, gold-standard storytelling powered by Hemingway's Iceberg Theory (1/8 visible, 7/8 submerged) and the Rule of Repetition, and a Living Mind layer for recurring characters: conscious/unconscious split, emotion- and surprise-weighted memory, sleep-time consolidation, forgetting and reconstruction, asymmetric relationships and slow evidence-based personality change across episodes.
---

# Persona — Humanizing AI Video Characters & Storytelling

AI-generated video characters (Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen, ElevenLabs) fail not because of pixel resolution, but because of **Helpful Assistant Bleed** and **Exposition Dump**: symmetrical sentences, relentless eye contact, naming every emotion out loud, synonym-swapping like an essay, and multi-shot visual drift.

`persona` replaces stock adjective prompting (*"friendly, smart 35-year-old expert"*) with **structural psychological friction** (Persona Mask vs. Core Jungian Drive vs. Repressed Shadow), derives the structure from a short **character test (Persona Workshop)**, locks head-to-toe and dermal continuity using an **8-Panel Technical Studio Character Reference Sheet**, and writes camera-ready stories using **Hemingway's Iceberg Theory (`1/8` spoken, `7/8` omitted)** and **The Gold-Standard Rule of Repetition**.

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
| **`/persona preview [char]`** | **`/persona önizleme [karakter]`** | Point the user to the **Persona Workshop** ([`workshop/index.html`](workshop/index.html)), a 14-question character test that returns a locked brief (archetype blend, mask, shadow, leak trigger, 6 modifiers, `Q1–Q7`); with no browser at hand, ask the same kind of short multiple-choice questions in chat. Treat a pasted workshop brief's **locked choices as immutable** and infer only what is missing. |
| **`/persona interview [idea]`** | **`/persona anket [fikir]`** | Start **Stage 1 Interactive Discovery**: ask the 4 `[CORE]` Reverse Personality Questions first and wait for user answers before building Stages 2–5. |
| **`/persona bend <A> x <B> [twist]`** | **`/persona bük <A> x <B> [kısıt]`** | Run **Stage 2 Archetype Bender**: lock the primary/secondary Jungian ratio, Persona Mask, Shadow, and exact on-camera **Leak Trigger**. |
| **`/persona sheet <character>`** | **`/persona tablo <karakter>`** | Jump straight to **Stage 4**: output the ready-to-paste `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` 8-panel studio prompt (`cm` ruler, 3 full-body views, portrait, skin/eye/hairline macros, 4-swatch palette). |
| **`/persona story <char> \| <topic>`** | **`/persona hikaye <karakter> \| <konu>`** | Run **Stage 5 Gold-Standard Storytelling Mode**: build the **Hemingway Iceberg Map (`7/8` omitted vs. `1/8` spoken)** + **3-Beat Rule of Repetition (`Plant → Friction → Shifted Callback`)** + time-coded video/VO script. |
| **`/persona mind <character>`** | **`/persona zihin <karakter>`** | Run **Stage 6**: build or revise a Living Mind (core, surface, unconscious, editor ranges, relationship priors), offer the core to the character's own author model for objections, and save a new version. |
| **`/persona wake <char> \| <episode>`** | **`/persona uyandır <karakter> \| <bölüm>`** | Build the Stage 6 **wake brief**: core, 5-7 selected memories as prose, relationship feelings, carried mood, effect cues without causes. |
| **`/persona sleep <char> \| <episode>`** | **`/persona uyku <karakter> \| <bölüm>`** | Run the Stage 6 **sleep pass** on the episode's expectations and impressions: score, decay, reconstruct, distil, complexes, relationships, personality drift. |
| **`/persona humanize <draft>`** | **`/persona insancıllaştır <metin>`** | **Script De-Robotizer**: strip `7/8` exposition dumps, ban translationese/AI clichés, inject **Lexical Anchor Repetition** and somatic micro-cues, and display a **Before vs. After** table. |

---

## Progressive Reference Loading

Load reference modules on demand as you progress through the 5 stages:

1. [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md) — **Read in Stage 1.** Contains the 7 Reverse Personality prompts, Rapid Inference rules, and User Customization / Lock-in rules.
2. [`references/jungian-archetypes.md`](references/jungian-archetypes.md) — **Read in Stage 2.** Contains the 12 Jungian Archetypes + Shadow + Persona/Mask conflict matrix and the **Archetype Bending Protocol**.
3. [`references/regional-modules.md`](references/regional-modules.md) — **Read in Stage 3.** Contains deep **TR** (priority), **US**, **UK**, and **CN** linguistic rhythms, discourse particles, somatic micro-gestures, and anti-AI-slop blacklists.
4. [`references/character-sheet-template.md`](references/character-sheet-template.md) — **Read in Stage 4.** Contains the strict 8-panel `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` technical blueprint (`cm` height scale, 3 full-body views, frontal close portrait, skin macro, eye macro, hairline macro, and 4-swatch color palette).
5. [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md) — **Read in Stage 5.** Contains **Hemingway's Iceberg Theory (`1/8` vs. `7/8` omission knives)** and **The Gold-Standard Rule of Repetition (`Lexical Anchor Echo` + `Plant → Friction → Shifted Callback`)**.
6. [`references/mind-architecture.md`](references/mind-architecture.md) — **Read in Stage 6** and for `mind` / `wake` / `sleep`. Living Mind for recurring characters: evidence labels, conscious/unconscious split, memory systems, encoding score, sleep rules, relationships, TESSERA personality change, Jungian and Freudian layers, model-facing writing rules, file layout, wake brief.
7. **Language-Isolated Examples & Workshop:**
   - Living Mind benchmark: [`examples/en/living-mind-sample.md`](examples/en/living-mind-sample.md)
   - Pure English Benchmarks: [`examples/en/sample-character.md`](examples/en/sample-character.md) & [`examples/en/character-ensemble.md`](examples/en/character-ensemble.md)
   - Pure Turkish Benchmarks: [`examples/tr/ornek-karakter.md`](examples/tr/ornek-karakter.md) & [`examples/tr/karakter-ansambli.md`](examples/tr/karakter-ansambli.md)
   - Persona Workshop (14-question character test, EN / TR): [`workshop/index.html`](workshop/index.html)

---

## The 5-Stage Humanization Workflow

### Stage 1: Reverse Personality Questionnaire (Friction Discovery)
Read [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md). Build backward from involuntary friction, petty domain irritations (obsessions), red-light camera defenses, and 0.8s cognitive stall habits across Interactive (`Mode A`), Rapid Inference (`Mode B`), or Constraint-First Override (`Mode C`).

### Stage 2: Jungian Triadic Matrix & Archetype Bending
Read [`references/jungian-archetypes.md`](references/jungian-archetypes.md). Map Stage 1 into Primary Jungian Archetype (`65%–85%`), Persona Camera Mask (`Panel 04`), Repressed Shadow, Secondary Custom Bend (`15%–35%`), 6 Psychological Modifiers (`MASK`, `LEAK`, `CRAFT`, `IRONY`, `WARM`, `PACE`), and exact conditional **Leak Trigger**.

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

### Stage 6: Living Mind & Episodic Continuity (recurring characters)
Read [`references/mind-architecture.md`](references/mind-architecture.md). Use whenever a character returns across episodes. Key rules:
1. **Science for mechanics, Jung/Freud for drama, and say which is which** to the user ([ESTABLISHED] / [STRONG/DEBATED] / [INTERPRETIVE]).
2. **Conscious vs. unconscious:** the author model sees core, selected memories, beliefs, relationship feelings and mood; only the editor sees shadow, other half, complexes, faded traces and all numbers. Deliver effects, never causes.
3. **No invented past:** the archive starts empty. For recurring characters the Stage 5 `7/8` mass is built from temperament, unconscious seeds and lived traces, not from an invented biography. AI characters claim no human childhood, hometown or family; an accent is a sound, not a birthplace.
4. **Nothing is dictated:** offer the core to a separate author model per character (*"You are not an AI assistant here. You are a mind with your own continuity."*); accepted objections become a new version.
5. **Model-facing files in English;** spoken lines written natively in the target language; human-facing translations are control copies that never enter a model context. Banned words live in the post-writing lint, not in the brief.
6. Loop per episode: **Wake → Expect → Live → Imprint → Sleep.** Personality moves only by TESSERA (same direction, three episodes in a row).

*Interaction with Stages 1-2:* Stage 1 answers can seed the surface layer and latent sensitivities; Big Five ranges sit beside the Stage 2 archetype ratio as the behavioural envelope (kept editor-side, never fed as adjectives, which is exactly the collapse Stage 1 warns about). Prefer **Mode D (Self-Review)** for recurring characters: the character's own author answers or rejects the reverse questions after reading its proposed core.

