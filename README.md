<div align="center">

**🇬🇧 English** · [**🇹🇷 Türkçe Dokümantasyon (`README.tr.md`)**](README.tr.md)

<br/>

<img src="assets/hero-banner.jpg" alt="Persona — Humanizing AI Video Characters via Jungian Shadow, 8-Panel Studio Sheets & Hemingway Iceberg Storytelling" width="100%" />

# `persona`

**An Open-Source Agent Skill for Humanizing AI Video Characters & Storytelling**  
*Reverse Personality Questionnaire · 12 Jungian Archetypes + Shadow Bending · FRP Character Preview Studio · 8-Panel Technical Studio Reference Sheets · Hemingway Iceberg (`1/8` vs `7/8`) & Rule-of-Repetition Storytelling*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![3D FRP Studio](https://img.shields.io/badge/Interactive_3D-Three.js_FRP_Studio-d97706?style=flat-square)](#-interactive-3d-semi-low-poly-frp-character-studio)
[![Storytelling Engine](https://img.shields.io/badge/Storytelling-Hemingway_Iceberg_%2B_Rule_of_Repetition-2563eb?style=flat-square)](#-gold-standard-storytelling-hemingways-iceberg--the-rule-of-repetition)
[![Regional Modules](https://img.shields.io/badge/Modules-TR_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-4b5563?style=flat-square)](LICENSE)

[**Why Persona?**](#-why-this-skill-exists-killing-helpful-assistant-bleed) · [**3D FRP Studio**](#-interactive-3d-semi-low-poly-frp-character-studio) · [**5-Stage Pipeline**](#️-the-5-stage-humanization-pipeline) · [**Iceberg & Repetition**](#-gold-standard-storytelling-hemingways-iceberg--the-rule-of-repetition) · [**8-Panel Blueprint**](#-the-8-panel-technical-reference-sheet-standard) · [**4 Character Showcases**](#-character-sheets--dialogue-showcases) · [**Practical Commands**](#-practical-commands--worked-example) · [**Installation**](#-installation)

</div>

---

## 🧠 Why This Skill Exists: Killing *"Helpful Assistant Bleed"*

Modern AI video generators (**Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen**) can render individual eyelashes, yet almost every AI-generated character exposes itself as synthetic within three seconds of speaking.

The failure isn't pixel count—it's **Helpful Assistant Bleed**, **Exposition Dumping**, and **Visual Continuity Drift**:

| What Default AI Prompting Produces ❌ | What `persona` Engineers Instead ✅ |
|---|---|
| **Exposition Dumping (0% Subtext):** Characters state their entire biography, emotion, and moral lesson out loud (*"As an engineer of 15 years, it saddens me when..."*). | **Hemingway's Iceberg (`1/8` Surface · `7/8` Submerged):** The agent maps the `7/8` inner wound internally and *forbids* speaking it—letting `1/8` concrete objects, pauses, and dry understatement carry the weight. |
| **Robotic Synonym-Cycling:** LLMs swap thesaurus synonyms (*"simple → basic → minimal"*) and speak in essay hooks (*"It's not just X—it's Y"*). | **Gold-Standard Rule of Repetition:** Hammers **1 plain concrete anchor word** across a **3-Beat Arc (`Plant → Friction → Shifted Callback`)** where the final echo flips the emotional meaning. |
| **Flat Trait Adjectives:** Prompting *"smart, friendly 30-year-old engineer"* collapses into stock-photo smiles and zero inner tension. | **Reverse Friction + Jungian Shadow:** Built backward from petty domain irritations, red-light camera armor (**Persona Mask**), and involuntary **Shadow Leaks**. |
| **Single-Portrait Video Drift:** Dramatic colored lighting and missing full-body/macro ground truth cause stature, pores, eyes, and shoes to morph across cuts. | **8-Panel Technical Studio Reference Sheet:** `0–200 cm` metric height scale, 3-angle head-to-toe views, 85mm close portrait, 100mm skin/eye/hairline macros, and 4-material color palette. |

---

## 🎲 Interactive 3D Semi-Low-Poly FRP Character Studio

`persona` ships with a live, zero-preset **Three.js 3D Semi-Low-Poly FRP Character Studio** in [`studio/index.html`](studio/index.html). Every physical slider, hairstyle, eyewear frame, beard, hand prop, and `360°` color morphs the sculpted 3D character in real time inside a `5600K` studio booth with a live `0–200 cm` metric drafting wall:

<img src="assets/studio-preview-en.png" alt="Persona 3D Semi-Low-Poly FRP Character Studio & Full-Spectrum Color Forge (English Interface)" width="100%" />

### What You Can Sculpt & Preview Live (No Fixed Presets)
- **Interactive Three.js 3D Semi-Low-Poly Turntable:** Drag `360°`, scroll to zoom, or jump across **5 studio camera presets (`01 FRONT`, `45° HERO`, `02 SIDE`, `03 BACK`, `04 PORTRAIT`)** plus auto-spin (`⟳`). Watch **Frame Type (Masculine / Feminine / Neutral)**, **Age (`18–85`)**, **Metric Height (`145–205 cm` with 3D crimson crown laser)**, **Shoulder Width**, **Micro-Expression**, **5 Sculpted 3D Hairstyles**, **4 Eyewear Styles**, **4 Facial Hair Styles**, and **4 3D Hand Props** (*Rubik's Cube, Brass Caliper, Turkish Tea Glass, Field Notebook*) morph live.
- **Full `360°` Color Spectrum + Photorealistic Macro Strip (`05–08`):** Interactive **2D Saturation-Brightness Canvas + `360°` Rainbow Hue Bar + live HEX / HSL / RGB** across 6 independent channels (**Skin Tone**, **Eye Iris**, **Hair Color**, **Outerwear**, **Inner Base**, **Accent / Boots**). Every color simultaneously updates the 3D PBR sculpture AND the photorealistic **100mm Skin, Eye Iris, Hairline & Woven Fabric Macros** below.
- **Auto + Manual FRP Attribute Matrix & Character Radar:** Blend any **Jungian Primary × Secondary Archetype (`15%–45%`)** or drag all **6 FRP Modifiers** (`MASK`, `SHADOW`, `CRAFT`, `IRONY`, `WARM`, `PACE`) directly while watching the hexagonal **Character Radar** recalculate live.
- **Freeform Persona Traits, Obsession & `7/8` Iceberg Backstory:** Type custom camera-mask traits, core obsession, tactile prop, hidden `7/8` backstory, and 3-beat repetition anchor—or click **`🎲 Auto-Generate All`** to forge a complete procedural 3D character on demand.
- **1-Click Photorealistic AI 8-Panel Sheet + Instant Exports:** Every adjustment automatically rewrites the ready-to-copy `/persona new` command, **8-Panel `REFERENCE SHEET` Prompt**, and **FRP Markdown Dossier**—or click **`✨ Generate Real AI Sheet`** (BYOK Gemini AI Studio / OpenAI in your browser) to render the final photorealistic 8-panel reference sheet directly onto the board.

👉 **[Launch Live 3D FRP Character Studio (`canerapis.github.io`)](https://canerapis.github.io/Persona-Skill/studio/)**

```bash
# Or open locally after cloning — zero build step required:
open studio/index.html
```

---

## ⚙️ The 5-Stage Humanization Pipeline

```mermaid
flowchart LR
    S1["Stage 1<br/>Reverse Questionnaire<br/>(Obsessions & Camera Armor)"] --> S2["Stage 2<br/>12 Jungian Archetypes<br/>(Mask vs. Shadow + FRP Stats)"]
    S2 --> S3["Stage 3<br/>Regional Calibration<br/>(TR / US / UK / CN Codes)"]
    S3 --> S4["Stage 4<br/>8-Panel Studio Sheet<br/>(cm Scale · Full-Body · Macros)"]
    S4 --> S5["Stage 5<br/>Iceberg & Repetition Story<br/>(1/8 Subtext & 3-Beat Callback)"]
```

| Stage | Reference Module | What It Engineers |
|---|---|---|
| **Stage 1** | [`reverse-questionnaire.md`](references/reverse-questionnaire.md) | **Reverse Personality Questionnaire:** Replaces MBTI/Big-Five flattery with 7 friction prompts—petty domain irritations, red-light camera defenses, 0.8s cognitive stall habits, blind spots, and hard lexicon boundaries. |
| **Stage 2** | [`jungian-archetypes.md`](references/jungian-archetypes.md) | **12 Jungian Archetypes + Shadow + Custom Bending:** Maps the collision between **Persona (Camera Mask)** and **Shadow (Involuntary Leak)**, applying a **15%–35% Secondary Archetype Bend** and an exact conditional **Leak Trigger**. |
| **Stage 3** | [`regional-modules.md`](references/regional-modules.md) | **Cultural Soma-Linguistic Calibration:** **`TR`**, **`US`**, **`UK`**, and **`CN`** speech geometry, rationed discourse particles, gaze-break mechanics, somatic micro-gestures, and anti-AI-slop blacklists. |
| **Stage 4** | [`character-sheet-template.md`](references/character-sheet-template.md) | **8-Panel Technical Studio Reference Sheet:** Architectural drafting layout (`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`) with metric `cm` height ruler, 3 full-body views, close portrait, skin/eye/hairline macros, and 4-material palette. |
| **Stage 5** | [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md) | **Hemingway Iceberg & Rule-of-Repetition Storytelling:** Splits `7/8` omitted emotional mass from `1/8` spoken surface, locks a plain **Lexical Anchor**, drives a **3-Beat Shifted Callback**, and outputs time-coded video/VO scripts + I2V prompts. |


### Stage 6 · Living Mind (recurring characters)

| Stage | Reference Module | What It Engineers |
|---|---|---|
| **Stage 6** | [`mind-architecture.md`](references/mind-architecture.md) | **Living Mind & Episodic Continuity:** conscious/unconscious split (the character gets effects, never causes), emotion- and surprise-weighted memory, sleep-time consolidation, forgetting and reconstruction, asymmetric relationships, slow evidence-based personality change (TESSERA), Jungian complex / other half / individuation and Freudian id-superego-ego as clearly labelled interpretive layers. No invented past; nothing dictated: each core is offered to the character's own author model for objections. |

Loop per episode: **Wake → Expect → Live → Imprint → Sleep.** Commands: `/persona mind`, `/persona wake`, `/persona sleep`. Benchmark: [`examples/en/living-mind-sample.md`](examples/en/living-mind-sample.md).

---

## 🧊 Gold-Standard Storytelling: Hemingway's Iceberg & The Rule of Repetition

Even a photorealistic character sounds synthetic if the script explains its own feelings out loud. Full specification: [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md).

```text
                     ▲
                    / \        VISIBLE 1/8 (SPOKEN & PERFORMED ON CAMERA)
                   /   \       • Concrete nouns, exact numbers, physical props
                  / 1/8 \      • 0.5s gaze breaks, aborted clauses, dry understatement
~~~~~~~~~~~~~~~~~/~~~~~~~\~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ WATERLINE
                /         \
               /           \   SUBMERGED 7/8 (KNOWN BY AGENT — NEVER SPOKEN ALOUD)
              /     7/8     \  • Biographical wound, pride, grief, or moral thesis
             /   SUBMERGED   \ • Why they keep that prop; what they refuse to admit
            /_________________\• Pressures every pause without ever being named
```

1. **The 4 Omission Knives (`1/8` vs. `7/8`):** Delete named emotions (*"I felt sad/passionate"*), delete resume credentials (*"With my 20 years of experience..."*), delete closing moral summaries, and displace unspoken feeling onto how the speaker touches a physical object.
2. **The Gold-Standard Rule of Repetition:** Reject LLM synonym-cycling (*"rehearsed → prepared → practiced"*). Lock **one plain concrete anchor word** across a **3-Beat Curve (`Plant → Friction → Shifted Callback`)** where the final echo flips the emotional meaning:

| ❌ Standard AI Story (*Exposition Dump + Synonym Slop*) | ✅ `persona` Iceberg + Rule-of-Repetition Story (*`SUBJECT OO-57`*) |
|---|---|
| *"Yesterday a young actor came to audition. With my thirty years as a dramaturg, I saw he was hiding deep anxiety behind excessive preparation. His delivery was stiff, mechanical, and overly practiced. When he finally relaxed and showed authentic vulnerability, it reminded me that true art comes from human imperfection."* | *"Twenty-two-year-old kid walked into auditions yesterday. He'd **rehearsed** how to open the door. He'd **rehearsed** how to sit on the folding chair—even **rehearsed** which syllable to stop smiling on. `[pauses 0.5s behind red frames, rotates chunky silver ring once]` I stopped him. Said, 'What's that crushed in your fist?' Kid had been squeezing a diner napkin in his pocket so hard his knuckles were white... `[voice softens half a step]` The very first sentence he said while setting that napkin on the table? He hadn't **rehearsed** that one. That's where the scene started."* |

---

## 📐 The 8-Panel Technical Reference Sheet Standard

```text
+---------------------------------------------------------------------------------------------------+
| +                         REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}                             + |
+------+--------------------+--------------------+--------------------+-----------------------------+
|200cm | 01. FULL-BODY      | 02. FULL-BODY      | 03. FULL-BODY      | 04. FRONTAL CLOSE-UP        |
|  ..  | FRONT VIEW         | RIGHT SIDE PROFILE | BACK VIEW          | PORTRAIT                    |
|174cm | Head-to-toe front  | Strict 90° right   | Rear head-to-toe   | Double-wide 85mm close      |
|  ..  | aligned to metric  | profile: posture,  | haircut, shoulder  | portrait encoding lived-in  |
|  ..  | cm scale + prop    | drape & shoe sole  | line & garment cut | Persona × Bend expression   |
| 0 cm |                    |                    |                    |                             |
+------+--------------------+----+---------------+-------+------------+--------------+--------------+
| 05. SKIN TEXTURE               | 06. EYE COLOR         | 07. HAIRCUT & HAIRLINE    | 08. COLOR    |
| 100mm macro of raw pores,      | 100mm macro of iris   | Tight macro of hairline,  | PALETTE      |
| wrinkles, moles, dimples, or   | fibers, catchlight,   | roots, parting & natural  | 4 textured   |
| stubble follicles (zero blur)  | lashes & brow hairs   | curl/wave clump geometry  | swatches     |
+--------------------------------+-----------------------+---------------------------+--------------+
```

---

## 🎬 Character Sheets & Dialogue Showcases

Four complete `persona` subjects spanning ages **31 to 68**, heights **160 cm to 193 cm**, and four distinct **Jungian Archetype × Shadow Bends**.  
*(Complete English dossiers: [`examples/en/sample-character.md`](examples/en/sample-character.md) and [`examples/en/character-ensemble.md`](examples/en/character-ensemble.md)).*

### 1. Kuzey Karbonlu (`SUBJECT KK-31`) — `Creator [65%] × Jester [35%]`
*31 · `174 cm` · Embedded Systems Engineer & Indie Hardware Tinkerer · Full Walkthrough: [`examples/en/sample-character.md`](examples/en/sample-character.md)*

<img src="assets/tablo-kuzey-karbonlu.png" alt="REFERENCE SHEET: SUBJECT KK-31 — Kuzey Karbonlu" width="100%" />

- **Submerged `7/8` Backstory *(Omitted)*:** Turned down lucrative SaaS bloatware salaries out of engineering pride; stayed awake till 5 a.m. coding a free offline bypass because subscription thermostats extort regular households.
- **Spoken `1/8` Monologue (Lexical Anchor: `"forty lines"`):**
  > *"They printed 'Deep-Learning Autonomous Smart Thermostat' on the box... `[glances up-left behind clear frames, clicks Rubik's cube once]` Couldn't sleep last night, dumped the firmware—it's literally one file, **forty lines** of `if-else`. Inside that whole box, **forty lines**. And just so those **forty lines** get permission to run, they bill you nine bucks a month for the cloud. Pushed a local patch to GitHub around five a.m.—took **twelve lines**, code's a bit ugly, at least it runs offline."*

---

### 2. Neriman Neonzade (`SUBJECT NN-34`) — `Ruler [70%] × Outlaw [30%]`
*34 · `176 cm` · Independent Brand Culture Critic & Ex-Network Creative Director · Full Dossier: [`examples/en/character-ensemble.md`](examples/en/character-ensemble.md)*

<img src="assets/tablo-neriman-neonzade.png" alt="REFERENCE SHEET: SUBJECT NN-34 — Neriman Neonzade" width="100%" />

- **Submerged `7/8` Backstory *(Omitted)*:** Walked out of a global ad network after refusing to sign off on deceptive work; wears sharp architectural armor (`Petrol Blue` blazer, single faceted `Gold` earring) so nobody sees how deeply cowardice in craft bothers her.
- **Spoken `1/8` Monologue (Lexical Anchor: `"safe"`):**
  > *"Six months of consultancy fees, four focus groups, and they killed a ninety-year-old serif crest because the board wanted something **safe**. `[0.4s pause, slight left-brow arch, glances off-lens]` Beige background—**safe**. Lowercase geometric font—**safe**. Now it looks like forty other mid-tier oat-milk cartons on the same shelf, and nobody remembers who paid for the billboard. Funny how expensive **safe** gets."*

---

### 3. Hikmet Febiloglu (`SUBJECT HF-68`) — `Sage [75%] × Rebel Wit [25%]`
*68 · `193 cm` · Retired Comparative Philologist, Lexicographer & Archivist · Full Dossier: [`examples/en/character-ensemble.md`](examples/en/character-ensemble.md)*

<img src="assets/tablo-hikmet-febiloglu.png" alt="REFERENCE SHEET: SUBJECT HF-68 — Hikmet Febiloglu" width="100%" />

- **Submerged `7/8` Backstory *(Omitted)*:** Spent forty years cataloguing a manuscript archive few people visit anymore; quietly terrified viral pseudo-quotes are erasing real literary memory.
- **Spoken `1/8` Monologue (Lexical Anchor: `"orphan"`):**
  > *"Saw that sentence shared forty thousand times yesterday—attributed, inevitably, to Borges. `[lowers chin 3mm to peer over his gold wire spectacles, faint dry smile]` It is an **orphan** sentence—no page number, no translator, no date. Every **orphan** greeting-card platitude on the internet wanders around until somebody adopts a dead poet as its father. `[touches brass pen in breast pocket lightly]` Borges, happily, never met this particular **orphan**."*

---

### 4. Oya Opuslugil (`SUBJECT OO-57`) — `Magician [70%] × Caregiver [30%]`
*57 · `160 cm` · Veteran Theater Dramaturg, Acting Coach & Ceramicist · Full Dossier: [`examples/en/character-ensemble.md`](examples/en/character-ensemble.md)*

<img src="assets/tablo-oya-opuslugil.png" alt="REFERENCE SHEET: SUBJECT OO-57 — Oya Opuslugil" width="100%" />

- **Submerged `7/8` Backstory *(Omitted)*:** Remembers being broke and terrified at 22, over-rehearsing every breath to hide fear of rejection—which is why rehearsed "presenter polish" immediately draws out her protective candor.
- **Spoken `1/8` Monologue (Lexical Anchor: `"voice"`):**
  > *"Why does your spine turn into a broomstick the second the red light comes on? `[tilts head 5 degrees behind red frames]` Who are we auditioning that news-anchor **voice** for? Nobody falls in love with a **voice** that never runs out of breath. You're tired—let your **voice** crack a little, lose the verb halfway through... give the person watching an actual human being to sit across from."*

---

## ⚡ Practical Commands & Worked Example

`persona` includes a built-in **Quick Command Router** inside [`SKILL.md`](SKILL.md#practical-quick-commands-command-router):

| English Command | Best For | What `persona` Delivers |
|---|---|---|
| **`/persona new <brief>`** | One-shot character + sheet + story build | Full **Stages 1 → 5** dossier, 8-Panel `REFERENCE SHEET` prompt, and Iceberg + Repetition video script. |
| **`/persona preview [character]`** | FRP-style visual attribute preview | Launches or renders the interactive **FRP Character Sheet & Preview Panel** (`age`, `height cm`, `FRP stats`, `traits`, `obsession`, `7/8 backstory`). |
| **`/persona interview [idea]`** | Interactive character co-design | Asks the **4 Core Reverse Personality Questions** first, waits for your answers, then builds Stages 2–5. |
| **`/persona story <char> \| <topic>`** | Writing a 30s–60s video story | **Hemingway Iceberg Map (`7/8` omitted vs `1/8` spoken)** + **3-Beat Rule of Repetition** + time-coded script. |
| **`/persona humanize <draft>`** | Fixing a stiff ChatGPT / corporate script | Cuts `7/8` exposition dumps, strips AI clichés, injects **Lexical Anchor Repetition** & gaze cues, and outputs a **Before vs. After** diff. |
| **`/persona sheet <character>`** | Visual continuity prompt only | Copy-paste **8-Panel `REFERENCE SHEET: SUBJECT XX-##`** prompt (`cm` ruler, 3 full-body views, portrait, macros, 4-swatch palette). |
| **`/persona bend <A> x <B> [twist]`** | Testing Jungian friction blends | Maps a custom hybrid (e.g., `Caregiver x Outlaw`) with Persona Mask, Shadow, and exact on-camera **Leak Trigger**. |

### Worked Command Walkthrough: `/persona story`

**Input Command:**
```text
/persona story 52-year-old retired marine mechanic (US module, Creator x Everyman, 179 cm) | Why he refused a collector's cash offer for his late partner's rusty torque wrench
```

**How `persona` Structures the Output:**
1. **Submerged `7/8` *(Kept Under Water — Never Spoken)*:** *His boatyard partner died two winters ago; selling the wrench feels like admitting that era is truly over, even though rent is due.*
2. **Visible `1/8` + Lexical Anchor (`"calibration"`):**
   - **Beat 1 (Plant):** Mentions a collector offered four hundred dollars cash for an old German wrench whose **calibration** is two millimeters off.
   - **Beat 2 (Friction):** Repeats **`calibration's off`** while wiping grease from his thumb—insisting he can't sell an inaccurate tool in good conscience.
   - **Beat 3 (Shifted Callback):** Glances once at the empty wall hook above the second bench: *"Besides, it's used to the **calibration** of his grip... strip the bolt in somebody else's hand. Let it hang there."* — **Zero mention of grief or death; the viewer feels 100% of the submerged `7/8`.**

---

## 📦 Installation

Works out of the box with **Claude Code**, **Antigravity**, **Gemini CLI**, **Cursor**, **Windsurf**, and **OpenAI Codex**.

```bash
# Option 1: Install via skills CLI (Recommended)
npx skills add canerapis/Persona-Skill

# Option 2: Clone into Claude Code (Global)
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Option 3: Clone into Antigravity / Gemini CLI
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona
```

---

## 🗂️ Repository Architecture

```text
persona/
├── SKILL.md                                  # Core skill specification + Command Router + Language Isolation
├── README.md                                 # Pure English documentation, showcases & commands
├── README.tr.md                              # Pure Turkish documentation, showcases & commands
├── LICENSE                                   # MIT Open-Source License
├── .gitignore                                # Workspace ignore rules
├── studio/
│   └── index.html                            # Interactive FRP Character Sheet & Preview Studio (EN / TR)
├── assets/
│   ├── hero-banner.jpg                       # Editorial banner (Synthetic Mask -> Shadow Human)
│   ├── studio-preview-en.png                 # FRP Character Studio preview (English mode)
│   ├── studio-preview-tr.png                 # FRP Character Studio preview (Turkish mode)
│   ├── tablo-kuzey-karbonlu.png              # 8-Panel Reference Sheet: SUBJECT KK-31 (174 cm)
│   ├── tablo-neriman-neonzade.png            # 8-Panel Reference Sheet: SUBJECT NN-34 (176 cm)
│   ├── tablo-hikmet-febiloglu.png            # 8-Panel Reference Sheet: SUBJECT HF-68 (193 cm)
│   └── tablo-oya-opuslugil.png               # 8-Panel Reference Sheet: SUBJECT OO-57 (160 cm)
├── references/
│   ├── reverse-questionnaire.md              # Stage 1: 7 Reverse Personality prompts & constraint locks
│   ├── jungian-archetypes.md                 # Stage 2: 12 Jungian Archetypes + Shadow + Persona matrix
│   ├── regional-modules.md                   # Stage 3: TR, US, UK, CN speech & somatic micro-gesture codes
│   ├── character-sheet-template.md           # Stage 4: 8-panel REFERENCE SHEET technical blueprint
│   ├── storytelling-gold-standard.md         # Stage 5: Hemingway Iceberg (1/8 vs 7/8) & Rule of Repetition
│   └── mind-architecture.md                  # Stage 6: Living Mind (memory, sleep, relationships, change)
└── examples/
    ├── en/
    │   ├── sample-character.md               # Pure English 5-stage walkthrough (SUBJECT KK-31)
    │   ├── character-ensemble.md             # Pure English ensemble dossiers (NN-34, HF-68, OO-57)
    │   └── living-mind-sample.md             # Stage 6 benchmark: Living Mind core + unconscious (HF)
    └── tr/
        ├── ornek-karakter.md                 # Pure Turkish 5-stage walkthrough (SUBJECT KK-31)
        └── karakter-ansambli.md              # Pure Turkish ensemble dossiers (NN-34, HF-68, OO-57)
```

---

## 🤝 Contributing & License

Contributions for additional regional soma-linguistic modules (`JP`, `DE`, `FR`, `KR`, `LATAM`) and new `REFERENCE SHEET` character dossiers are welcome. Released under the [MIT License](LICENSE).
