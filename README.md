<div align="center">

**🇬🇧 English** · [**🇹🇷 Türkçe (`README.tr.md`)**](README.tr.md)

<br/>

<img src="assets/hero-banner.jpg" alt="Persona — Humanizing AI Video Characters via Jungian Shadow, 8-Panel Studio Sheets & Hemingway Iceberg Storytelling" width="100%" />

# `persona`

**An open-source agent skill for building AI video characters that don't sound like AI.**  
*Reverse Personality Questionnaire · 12 Jungian Archetypes + Shadow · Regional Speech Calibration · 8-Panel Studio Reference Sheet · Hemingway Iceberg & Rule of Repetition · Living Mind for recurring characters*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![Workshop](https://img.shields.io/badge/Character_Test-Persona_Workshop-2b56c5?style=flat-square)](#-persona-workshop-a-character-test)
[![Storytelling](https://img.shields.io/badge/Storytelling-Iceberg_%2B_Repetition-2563eb?style=flat-square)](#-storytelling-the-iceberg-and-the-rule-of-repetition)
[![Regional Modules](https://img.shields.io/badge/Modules-TR_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-4b5563?style=flat-square)](LICENSE)

[**Why**](#-why-this-skill-exists) · [**Install**](#-installation) · [**Quick Start**](#-quick-start) · [**Commands**](#-commands) · [**Workshop**](#-persona-workshop-a-character-test) · [**Workflows**](#-typical-workflows) · [**Pipeline**](#️-the-pipeline) · [**Examples**](#-worked-examples) · [**Tips**](#-tips--limits)

</div>

---

## 🧠 Why This Skill Exists

Modern video models (Veo, Sora, Kling, Runway, Wan, HeyGen) can render individual eyelashes, yet most AI characters give themselves away within three seconds of speaking. The problem is rarely pixels. It is the writing and the continuity:

| What default prompting produces ❌ | What `persona` builds instead ✅ |
|---|---|
| **Exposition dumping.** The character states its biography, its feelings and the moral of the story out loud (*"As an engineer of fifteen years, it saddens me when..."*). | **Hemingway's Iceberg.** The agent maps the hidden `7/8` (wound, pride, motive) and forbids saying it; the spoken `1/8` carries it through concrete objects, numbers and pauses. |
| **Synonym cycling and essay rhythm.** *"simple → basic → minimal"*, *"It's not just X, it's Y."* | **Rule of Repetition.** One plain anchor word repeated across three beats (`Plant → Friction → Shifted Callback`); the last echo changes its meaning. |
| **Flat adjectives.** *"Smart, friendly 30-year-old engineer"* collapses into a stock-photo smile. | **Friction first.** Built backward from petty irritations, camera defenses and an involuntary **Shadow leak**, with a Jungian archetype blend. |
| **Visual drift between shots.** One moody portrait gives the model no ground truth, so height, skin, eyes and shoes morph across cuts. | **8-Panel Studio Reference Sheet.** A `0–200 cm` height scale, three full-body views, a close portrait, skin/eye/hairline macros and a 4-swatch palette. |
| **Amnesia across episodes.** A recurring host is a new person every time. | **Living Mind.** Memory that fades and consolidates, relationships that drift, personality that changes slowly and only on evidence. |

---

## 📦 Installation

Works with any agent that reads `SKILL.md` skills: **Claude Code**, **Gemini CLI / Antigravity**, **Cursor**, **Windsurf**, **OpenAI Codex**.

```bash
# Option 1: skills CLI (recommended)
npx skills add canerapis/Persona-Skill

# Option 2: Claude Code (global skills folder)
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Option 3: Gemini CLI / Antigravity
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona
```

For a single project, clone into that project's skills folder instead (for Claude Code: `.claude/skills/persona`). No build step and no dependencies are needed; the workshop is a single HTML file.

---

## 🚀 Quick Start

Once installed, talk to your agent as usual and either use a command or simply describe what you need. The skill loads its reference files only when the current stage needs them.

```text
/persona new 44-year-old night-shift ER nurse who hosts a short explainer series about hospital myths
```

You get back, in one pass:

1. **A friction profile** from the reverse questionnaire (what irritates them, how they defend on camera, how they stall).
2. **An archetype blend** such as `Caregiver 70% × Outlaw 30%`, with Persona mask, Shadow and the exact **leak trigger**.
3. **Speech calibration** for the chosen region (rhythm, discourse particles, gaze breaks, banned clichés).
4. **A ready-to-paste 8-panel reference sheet prompt** for your image model.
5. **A 30–60 second script** built on the Iceberg split and a three-beat anchor word, with time codes and an image-to-video shot prompt.

Prefer to co-design? Start with `/persona interview` and the agent asks four core questions before building anything.

> **Language rule.** Output never mixes languages. English commands return 100% English; Turkish commands (`/persona oluştur`, `/persona hikaye`, …) return 100% Turkish. Only the raw image-model tokens inside the Stage 4 code block stay in English.

---

## ⚡ Commands

The full router lives in [`SKILL.md`](SKILL.md#practical-quick-commands-command-router).

| English | Turkish | What it does |
|---|---|---|
| **`/persona new <brief>`** | `/persona oluştur <özet>` | Runs Stages 1 → 5 end to end: dossier, 8-panel sheet prompt and Iceberg + Repetition script. |
| **`/persona interview [idea]`** | `/persona anket [fikir]` | Asks the four core reverse questions, waits for your answers, then builds Stages 2–5. |
| **`/persona bend <A> x <B> [twist]`** | `/persona bük <A> x <B> [kısıt]` | Stage 2 only: a custom archetype blend (e.g. `Caregiver x Outlaw`) with mask, Shadow and leak trigger. |
| **`/persona sheet <character>`** | `/persona tablo <karakter>` | Stage 4 only: the copy-paste `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` prompt. |
| **`/persona story <char> \| <topic>`** | `/persona hikaye <karakter> \| <konu>` | Stage 5 only: Iceberg map, three-beat repetition and a time-coded script. |
| **`/persona humanize <draft>`** | `/persona insancıllaştır <metin>` | De-robotizes an existing script: cuts exposition, strips AI clichés, adds anchor repetition and gaze cues, shows a Before / After table. |
| **`/persona preview [char]`** | `/persona önizleme [karakter]` | Opens the Persona Workshop, a 14-question character test (or asks the same questions in chat), and returns the profile as a locked brief. |
| **`/persona mind <character>`** | `/persona zihin <karakter>` | Stage 6: builds or revises a Living Mind and offers the core to the character's own author model for objections. |
| **`/persona wake <char> \| <episode>`** | `/persona uyandır <karakter> \| <bölüm>` | Stage 6: writes the wake brief for an episode (core, selected memories, relationship feelings, mood). |
| **`/persona sleep <char> \| <episode>`** | `/persona uyku <karakter> \| <bölüm>` | Stage 6: runs the sleep pass after an episode (score, decay, consolidate, update relationships and traits). |

Commands are shortcuts, not requirements. *"Make this script sound less like a chatbot"* triggers the same humanize flow.

---

## 🧭 Typical Workflows

**A one-off character for an ad, short or explainer**  
`/persona new <brief>` → paste the Stage 4 prompt into your image model → use the sheet as the reference image for every video generation → record or synthesize the Stage 5 script.

**You already have a script and it sounds synthetic**  
`/persona humanize <paste script>` → review the Before / After table → optionally `/persona story` to rebuild it around one anchor word.

**You want control over who the character is**  
`/persona interview <idea>` → answer the questions → `/persona bend` to try a different archetype mix → `/persona sheet`.

**A recurring host, cast or series**  
Build the character once (`new` or `interview`) → `/persona mind <character>` to create the Living Mind → before each episode `/persona wake <character> | <episode>` → write and record → after the episode `/persona sleep <character> | <episode>`. The archive starts empty; nothing is invented about the past.

**Several characters in one scene**  
Build each one separately, then give each its own author model when writing dialogue so that voices and motifs do not converge.

---

## 🧪 Persona Workshop: a character test

[`workshop/index.html`](workshop/index.html) builds a character the way a personality test works: fourteen short multiple-choice questions, one per screen, one tap each. The questions look simple; the answers set the structure underneath.

<img src="assets/workshop-question-en.png" alt="Persona Workshop: one question per screen" width="100%" />

| You answer | The workshop derives |
|---|---|
| 4 situational questions ("Walking into a room, what do they notice first?") | Primary and secondary Jungian archetype with a `65–85%` ratio, mask and shadow |
| 7 reverse-questionnaire questions | Stage 1 answers `Q1–Q7`, sent as locked choices |
| "When patience runs out, what do we see?" | The leak trigger: what sets it off, what the body does, what the speech turns into |
| Every answer | The six modifiers (`MASK`, `LEAK`, `CRAFT`, `IRONY`, `WARM`, `PACE`) |
| Pace and register | The Stage 3 regional register |

<img src="assets/workshop-result-en.png" alt="Persona Workshop: character profile beside the ready-to-paste command" width="100%" />

- **Result:** a character profile beside the ready-to-paste `/persona new`, `/persona story` or `/persona mind` command, in English or Turkish.
- **Nothing is forced:** skip any question and the skill infers it; write your own answer where the options do not fit; change any answer with one tap.
- **Random character:** rolls a name, a profession and a full set of answers.
- **Private:** one HTML file, no build step, no network calls. Characters stay in your browser, with JSON export and import.

👉 **[Open the workshop](https://canerapis.github.io/Persona-Skill/workshop/)** or run it locally:

```bash
open workshop/index.html          # macOS
xdg-open workshop/index.html      # Linux
```

---

## ⚙️ The Pipeline

```mermaid
flowchart LR
    S1["Stage 1<br/>Reverse Questionnaire"] --> S2["Stage 2<br/>Jungian Archetypes<br/>Mask vs. Shadow"]
    S2 --> S3["Stage 3<br/>Regional Calibration<br/>TR / US / UK / CN"]
    S3 --> S4["Stage 4<br/>8-Panel Studio Sheet"]
    S4 --> S5["Stage 5<br/>Iceberg & Repetition Script"]
    S5 -. recurring characters .-> S6["Stage 6<br/>Living Mind"]
```

| Stage | Reference | What it builds |
|---|---|---|
| **1** | [`reverse-questionnaire.md`](references/reverse-questionnaire.md) | Seven friction prompts instead of flattering personality tests: petty irritations, camera defenses, stall habits, blind spots, lexical boundaries. Interactive, rapid-inference, constraint-first or self-review modes. |
| **2** | [`jungian-archetypes.md`](references/jungian-archetypes.md) | Primary archetype (`65–85%`) bent by a secondary (`15–35%`), the Persona mask, the repressed Shadow, six modifiers and a precise on-camera **leak trigger**. |
| **3** | [`regional-modules.md`](references/regional-modules.md) | `TR`, `US`, `UK` and `CN` speech geometry: sentence shape, rationed particles, gaze breaks, micro-gestures and an anti-AI-slop blacklist. |
| **4** | [`character-sheet-template.md`](references/character-sheet-template.md) | The 8-panel `REFERENCE SHEET` prompt: neutral backdrop, flat `5600K` light, `85mm`/`100mm` optics, metric ruler. |
| **5** | [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md) | Iceberg split, the four omission knives, one anchor word over three beats, a Before / After diagnostic, a time-coded script and an I2V shot prompt. |
| **6** | [`mind-architecture.md`](references/mind-architecture.md) | Living Mind for recurring characters: conscious vs. editor-only unconscious, emotion- and surprise-weighted memory, sleep-time consolidation, forgetting, asymmetric relationships and slow, evidence-based personality change (TESSERA). Jung and Freud appear only as clearly labelled interpretive layers. |

**Stage 6 principles in one paragraph.** The character receives *effects, never causes*. The archive starts empty, so no past is invented, and an AI character claims no human childhood or hometown. Nothing is dictated: the proposed core is offered to the character's own author model (*"You are not an AI assistant here. You are a mind with your own continuity."*) and accepted objections become a new version. Model-facing files are written in English; spoken lines are written natively in the target language. The episode loop is **Wake → Expect → Live → Imprint → Sleep**.

---

## 🧊 Storytelling: The Iceberg and the Rule of Repetition

A photorealistic character still sounds synthetic if the script explains its own feelings. Full specification: [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md).

```text
                     ▲
                    / \        VISIBLE 1/8 (SPOKEN & PERFORMED)
                   /   \       • Concrete nouns, exact numbers, physical props
                  / 1/8 \      • Gaze breaks, aborted clauses, dry understatement
~~~~~~~~~~~~~~~~~/~~~~~~~\~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ WATERLINE
                /         \
               /           \   SUBMERGED 7/8 (KNOWN TO THE AGENT, NEVER SAID)
              /     7/8     \  • The wound, the pride, the grief, the thesis
             /   SUBMERGED   \ • Why they keep that object; what they won't admit
            /_________________\• Pressures every pause without being named
```

1. **The four omission knives:** no named emotions, no résumé credentials, no closing moral, and unspoken feeling moved onto how the speaker handles an object.
2. **The Rule of Repetition:** one plain anchor word, three beats, and a final echo that flips its meaning.

| ❌ Default AI monologue | ✅ `persona` monologue (anchor: **"rehearsed"**) |
|---|---|
| *"Yesterday a young actor came to audition. With my thirty years as a drama coach, I saw he was hiding deep anxiety behind excessive preparation. When he finally relaxed and showed authentic vulnerability, it reminded me that true art comes from human imperfection."* | *"Twenty-two-year-old kid walked in yesterday. He'd **rehearsed** how to open the door. He'd **rehearsed** how to sit on the folding chair, even **rehearsed** which syllable to stop smiling on. `[half-second pause, turns her ring once]` I asked what was in his fist. A diner napkin, squeezed white. `[voice drops half a step]` The first sentence he said while putting that napkin on the table? He hadn't **rehearsed** that one. That's where the scene started."* |

---

## 📐 The 8-Panel Reference Sheet

```text
+---------------------------------------------------------------------------------------------------+
| +                         REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}                             + |
+------+--------------------+--------------------+--------------------+-----------------------------+
|200cm | 01. FULL-BODY      | 02. FULL-BODY      | 03. FULL-BODY      | 04. FRONTAL CLOSE-UP        |
|  ..  | FRONT VIEW         | RIGHT SIDE PROFILE | BACK VIEW          | PORTRAIT                    |
|174cm | Head-to-toe front  | Strict 90° right   | Rear head-to-toe   | 85mm close portrait with    |
|  ..  | aligned to the     | profile: posture,  | haircut, shoulder  | the Persona × Bend          |
|  ..  | metric scale       | drape & shoe sole  | line & garment cut | expression                  |
| 0 cm |                    |                    |                    |                             |
+------+--------------------+----+---------------+-------+------------+--------------+--------------+
| 05. SKIN TEXTURE               | 06. EYE COLOR         | 07. HAIRCUT & HAIRLINE    | 08. COLOR    |
| 100mm macro: pores, lines,     | 100mm macro: iris     | Macro of hairline, roots, | PALETTE      |
| moles, stubble (zero blur)     | fibers, lashes, brows | parting & curl geometry   | 4 swatches   |
+--------------------------------+-----------------------+---------------------------+--------------+
```

Generate the sheet once, approve it, and pass that same sheet as the reference for every later image or video. Don't feed later frames back in as references; drift compounds.

---

## 🎬 Worked Examples

The characters below are illustrations only; build your own with `/persona new`.

### `/persona story`: a retired marine mechanic

```text
/persona story 52-year-old retired marine mechanic (US module, Creator x Everyman, 179 cm) | Why he refused a collector's cash offer for his late partner's torque wrench
```

1. **Submerged `7/8` (never spoken):** his boatyard partner died two winters ago; selling the wrench would mean admitting that era is over, even though rent is due.
2. **Visible `1/8`, anchor `"calibration"`:**
   - **Plant:** a collector offered four hundred dollars cash for an old wrench whose **calibration** is two millimeters off.
   - **Friction:** wiping grease off his thumb, he repeats that the **calibration's off** and he can't sell a bad tool in good conscience.
   - **Shifted callback:** a glance at the empty hook above the second bench: *"Besides, it's used to the **calibration** of his grip. Strip the bolt in somebody else's hand. Let it hang there."*

Grief and death are never mentioned; the viewer feels all of it.

### `/persona bend`: a city-desk fact-checker

```text
/persona bend Sage x Jester | fact-checker who hosts a weekly debunk segment, UK module
```

- **Blend:** `Sage 75% × Jester 25%`.
- **Persona mask:** unhurried, precise, almost bored on camera.
- **Shadow:** a fear of being publicly wrong that turns into pedantry.
- **Leak trigger:** when a guest says *"everyone knows"*, the dry joke arrives half a second too fast and the gaze breaks down-left.

### `/persona humanize`: a product explainer

| Before | After (anchor: **"three taps"**) |
|---|---|
| *"Our innovative app revolutionizes the way you manage your finances. It's not just a budgeting tool, it's a complete financial companion that empowers you to take control."* | *"Rent, phone, the gym you keep meaning to cancel. **Three taps**. `[looks off-lens, half-smile]` My dad kept that in a notebook for thirty years. **Three taps**, and the notebook's still in his drawer. He just doesn't open it on the first of the month anymore."* |

More complete walkthroughs live in [`examples/`](examples/) (English in `examples/en/`, Turkish in `examples/tr/`).

---

## 💡 Tips & Limits

- **Give friction, not adjectives.** "Hates when people round 0.5 up" beats "detail-oriented".
- **Lock the sheet before video.** Approve one reference sheet per character and reuse it for every generation.
- **Pick the region deliberately.** The Stage 3 module changes sentence shape, particles and gestures; the wrong one sounds like a dub.
- **Keep the `7/8` private.** If a line starts explaining the backstory, cut it; that's the most common way a script slides back into exposition.
- **Recurring characters need Stage 6.** Without it, every episode starts from zero.
- **It's a writing and prompting skill.** It does not call image or video APIs itself; the workshop only writes the command you paste.

---

## 🗂️ Repository Layout

```text
persona/
├── SKILL.md                         # Skill spec, command router, language rule
├── README.md / README.tr.md         # Documentation (EN / TR)
├── workshop/index.html              # Persona Workshop: 14-question character test (EN / TR)
├── studio/index.html                # Earlier 3D studio, kept for reference
├── assets/                          # Banner, workshop screenshots, macro textures, sample sheets
├── references/
│   ├── reverse-questionnaire.md     # Stage 1
│   ├── jungian-archetypes.md        # Stage 2
│   ├── regional-modules.md          # Stage 3
│   ├── character-sheet-template.md  # Stage 4
│   ├── storytelling-gold-standard.md# Stage 5
│   └── mind-architecture.md         # Stage 6
└── examples/
    ├── en/                          # English benchmarks (walkthrough, ensemble, Living Mind sample)
    └── tr/                          # Turkish benchmarks
```

---

## 🤝 Contributing & License

New regional modules (`JP`, `DE`, `FR`, `KR`, `LATAM`), new example dossiers and workshop improvements are welcome. Released under the [MIT License](LICENSE).
