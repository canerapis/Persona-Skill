---
name: persona
description: Build psychologically grounded, non-robotic AI video characters and stories from scratch. Eliminates didactic "helpful AI assistant" tone via a Reverse Personality Questionnaire, 12 Jungian Archetypes + Shadow bending, deep regional speech/gesture calibration (TR, US, UK, CN), an 8-panel technical studio character reference sheet (cm height scale, full-body, close portrait, skin/eye/hairline macros, color palette), and gold-standard storytelling powered by Hemingway's Iceberg Theory (1/8 visible, 7/8 submerged) and the Rule of Repetition.
---

# Persona — Humanizing AI Video Characters & Storytelling

AI-generated video characters (Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen, ElevenLabs) fail not because of pixel resolution, but because of **Helpful Assistant Bleed** and **Exposition Dump**: symmetrical sentences, relentless eye contact, naming every emotion out loud, synonym-swapping like an essay, and multi-shot visual drift.

`persona` replaces stock adjective prompting (*"friendly, smart 35-year-old expert"*) with **structural psychological friction** (Persona Mask vs. Core Jungian Drive vs. Repressed Shadow), locks head-to-toe and dermal continuity using an **8-Panel Technical Studio Character Reference Sheet**, and writes camera-ready stories using **Hemingway's Iceberg Theory (`1/8` spoken, `7/8` omitted)** and **The Gold-Standard Rule of Repetition**.

---

## When to Trigger This Skill

Activate `persona` whenever the user wants to:
- Create a realistic recurring AI video character, host, documentary subject, brand persona, or fictional cast member.
- Write or rewrite video/voiceover monologues using **Hemingway's Iceberg subtext** and **Rule-of-Repetition** storytelling instead of robotic ChatGPT/dubbing prose.
- Generate an 8-panel technical studio character reference sheet (`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`) for consistent multi-shot AI video generation.
- Calibrate culturally authentic speech and micro-gestures (`TR` deep/priority, `US`, `UK`, `CN`).

---

## Practical Quick Commands (Command Router)

Users can invoke `persona` conversationally or via fast shorthand commands (accept both `/persona <cmd>` and `persona <cmd>` in English or Turkish):

| Shorthand Command | What to Execute |
|---|---|
| **`/persona new <brief>`**<br/>*(or `/persona oluştur <özet>`)* | Run the **complete 5-Stage Pipeline** end-to-end in Rapid Inference Mode (Stages 1 → 5), outputting the full dossier, 8-panel sheet prompt, and Iceberg + Repetition video script. |
| **`/persona interview [concept]`**<br/>*(or `/persona anket [konsept]`)* | Start **Stage 1 Interactive Discovery**: ask the 4 `[CORE]` Reverse Personality Questions first and wait for user answers before building Stages 2–5. |
| **`/persona bend <Primary> x <Secondary> [twist]`**<br/>*(or `/persona bük ...`)* | Run **Stage 2 Archetype Bender**: lock the requested primary/secondary Jungian ratio (e.g., `Sage x Outlaw`), define the Persona Mask, Shadow, and exact on-camera **Leak Trigger**. |
| **`/persona sheet <character>`**<br/>*(or `/persona tablo <karakter>`)* | Jump straight to **Stage 4**: output the ready-to-paste `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` 8-panel studio prompt (`cm` ruler, 3 full-body views, portrait, skin/eye/hairline macros, 4-swatch palette). |
| **`/persona story <character> \| <topic>`**<br/>*(or `/persona hikaye <karakter> \| <konu>`)* | Run **Stage 5 Gold-Standard Storytelling Mode**: build the **Hemingway Iceberg Map (`7/8` submerged vs. `1/8` visible)** + **3-Beat Rule of Repetition (`Plant → Friction → Shifted Callback`)** + time-coded video/VO script. |
| **`/persona humanize <draft script>`**<br/>*(or `/persona insancıllaştır <metin>`)* | **Script De-Robotizer**: strip exposition dumps (`7/8` Iceberg knife), ban translationese/AI clichés (`Stage 3`), inject **Lexical Anchor Repetition** and somatic micro-cues, and show a **Before vs. After** table. |

---

## Progressive Reference Loading

Load reference modules on demand as you progress through the 5 stages:

1. [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md) — **Read in Stage 1.** Contains the 7 Reverse Personality prompts, Rapid Inference rules, and User Customization / Lock-in rules.
2. [`references/jungian-archetypes.md`](references/jungian-archetypes.md) — **Read in Stage 2.** Contains the 12 Jungian Archetypes + Shadow + Persona/Mask conflict matrix and the **Archetype Bending Protocol**.
3. [`references/regional-modules.md`](references/regional-modules.md) — **Read in Stage 3.** Contains deep **TR** (priority), **US**, **UK**, and **CN** linguistic rhythms, discourse particles, somatic micro-gestures, and anti-AI-slop blacklists.
4. [`references/character-sheet-template.md`](references/character-sheet-template.md) — **Read in Stage 4.** Contains the strict 8-panel `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` technical blueprint (`cm` height scale, 3 full-body views, frontal close portrait, skin macro, eye macro, hairline macro, and 4-swatch color palette).
5. [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md) — **Read in Stage 5.** Contains **Hemingway's Iceberg Theory (`1/8` vs. `7/8` omission knives)** and **The Gold-Standard Rule of Repetition (`Lexical Anchor Echo` + `Plant → Friction → Shifted Callback`)**.
6. [`examples/sample-tr-character.md`](examples/sample-tr-character.md) & [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md) — Consult as gold-standard output benchmarks.

---

## The 5-Stage Humanization Workflow

Execute sequentially (unless a targeted quick command like `/persona sheet` or `/persona humanize` explicitly requests a single stage).

### Stage 1: Reverse Personality Questionnaire (Friction Discovery)

Read [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md). Build backward from involuntary friction, petty domain irritations, red-light camera defenses, and 0.8s cognitive stall habits:
- **Mode A — Interactive Discovery:** Present the **7 Reverse Questions** (or 4 `[CORE]` questions) and wait for answers.
- **Mode B — Rapid Brief-to-Inference:** Deduce specific, non-cliché answers autonomously and display them in an auditable table.
- **Mode C — Constraint-First Override:** Treat user twists as immutable locks and deduce psychological consequences around them.

---

### Stage 2: Jungian Triadic Matrix & Archetype Bending

Read [`references/jungian-archetypes.md`](references/jungian-archetypes.md). Map Stage 1 into:
1. **Primary Jungian Archetype (65%–85%):** 1 of the 12 Jungian motors.
2. **The Persona (Camera Mask):** How they *try* to appear during the first 5 seconds on camera (`Panel 04` baseline).
3. **The Shadow (Involuntary Leak):** The repressed flaw/fatigue that leaks when patience thins.
4. **Custom Archetype Bend (15%–35%):** Secondary contrasting archetype or user constraint + exact conditional **Leak Trigger**.

---

### Stage 3: Regional & Cultural Soma-Linguistic Calibration

Read [`references/regional-modules.md`](references/regional-modules.md) (`TR` [deep/priority], `US`, `UK`, `CN`). Lock:
1. **Cadence & Syntax Geometry** (e.g., Turkish pronoun-dropping & *devrik* post-verbal qualifiers).
2. **Rationed Discourse Particles** (1–2 natural cognitive-search pivots per 30s, never caricatured).
3. **Somatic & Ocular Micro-Codes** (lateral gaze breaks while thinking, TR 2mm chin-lift negation, tactile prop habits).
4. **Anti-AI-Slop Blacklist** (banning translationese calques like *"Günün sonunda"*, *"Harika bir soru!"*, *"It's not just X—it's Y"*, *"Let's dive in"*).

---

### Stage 4: 8-Panel Technical Studio Character Reference Sheet

Read [`references/character-sheet-template.md`](references/character-sheet-template.md). Output a ready-to-paste prompt for **`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`** enforcing:
- **Drafting Header & Metric Scale:** `#D8D8D8` technical frame, `+` crosshairs, bold header `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`, and left vertical **`0 cm` to `200 cm` height ruler** highlighting `{HEIGHT_CM} cm` in bold.
- **Studio Optics:** Seamless neutral `#BDBDBD` gray backdrop, flat `5600K` studio light, `85mm` portrait + `100mm` macro lenses, zero airbrushing.
- **Exact 8 Panels:**
  - `01. FULL-BODY FRONT VIEW` · `02. FULL-BODY RIGHT SIDE PROFILE VIEW` · `03. FULL-BODY BACK VIEW` · `04. FRONTAL CLOSE-UP PORTRAIT` (double-wide expressive Persona × Bend portrait)
  - `05. SKIN TEXTURE` (100mm macro pores/lines/follicles) · `06. EYE COLOR` (100mm macro iris/lashes/brow) · `07. HAIRCUT & HAIRLINE` · `08. COLOR PALETTE` (4 textured material swatches).

---

### Stage 5: Gold-Standard Storytelling & Natural Video Dialogue

Read [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md). Never output a didactic essay disguised as speech.

#### Mandatory Storytelling & Speech Laws
1. **Hemingway's Iceberg Split (`1/8` Visible · `7/8` Submerged):**
   - Explicitly define the **Submerged `7/8`** (the wound, pride, memory, or moral thesis) and **forbid the character from stating it aloud**.
   - Restrict spoken dialogue to the **Visible `1/8`**: concrete nouns, specific numbers, understated friction, and how they handle a physical object/prop. Cut named emotions (*"I feel sad/passionate"*) and delete closing moral summaries.
2. **The Gold-Standard Rule of Repetition (*Tekrar Kuralı*):**
   - **Lexical Anchor Echo:** Reject LLM synonym-cycling. Choose **1 plain concrete word, number, or phrase** and repeat it verbatim across clauses with shifting emotional pressure (e.g., *"kırk satır → kırk satır → o kırk satır"* / *"rehearsed → rehearsed → hadn't rehearsed"*).
   - **3-Beat Narrative Escalation (`Plant → Friction → Shifted Callback`):** Plant the concrete anchor casually in **Beat 1**, escalate under Shadow friction in **Beat 2**, and repeat the anchor a final time in **Beat 3** where its meaning flips—ending immediately on the callback without a YouTuber CTA.
3. **Cognitive Search & Somatic Contradiction:** Enter *in medias res*, include at least one mid-sentence self-correction with an off-lens gaze break, and pair restrained words with contrasting physical micro-cues.

#### Required Stage 5 Deliverables
1. **Iceberg & Repetition Blueprint Box:**
   - `Submerged 7/8 (Omitted)` vs. `Visible 1/8 (Performed)`
   - `Lexical / Somatic Anchor` + `Beat 1 (Plant) → Beat 2 (Friction) → Beat 3 (Shifted Callback)`
2. **Diagnostic Contrast Box (Before vs. After):** Default robotic/expository AI script vs. humanized `persona` Iceberg + Repetition output.
3. **Time-Coded Camera & Voiceover Script:** Spoken lines paired inline with `[Ocular / Somatic Micro-Cue]` and `(Vocal Prosody / Breath Note)`.
4. **Downstream Image-to-Video Shot Prompt(s):** Ready-to-paste Veo 3 / Kling / Runway / Sora prompt referencing the Stage 4 sheet.
