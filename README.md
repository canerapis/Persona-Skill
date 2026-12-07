<div align="center">

<img src="assets/hero-banner.jpg" alt="Persona — Humanizing AI Video Characters via Jungian Shadow, 8-Panel Studio Sheets & Hemingway Iceberg Storytelling" width="100%" />

# `persona`

**An Open-Source Agent Skill for Humanizing AI Video Characters & Storytelling**  
*Reverse Personality Questionnaire · 12 Jungian Archetypes + Shadow Bending · Cultural Soma-Linguistics (`TR` / `US` / `UK` / `CN`) · 8-Panel Technical Studio Reference Sheets · Hemingway Iceberg (`1/8` vs `7/8`) & Rule-of-Repetition Storytelling*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![Storytelling Engine](https://img.shields.io/badge/Storytelling-Hemingway_Iceberg_%2B_Rule_of_Repetition-7c3aed?style=flat-square)](#-gold-standard-storytelling-hemingways-iceberg--the-rule-of-repetition)
[![Video Pipelines](https://img.shields.io/badge/Ready_For-Veo_3_%7C_Sora_%7C_Kling_%7C_Runway_%7C_ElevenLabs-2563eb?style=flat-square)](#-character-sheets--dialogue-showcases)
[![Regional Modules](https://img.shields.io/badge/Modules-TR_(Deep)_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-d97706?style=flat-square)](LICENSE)

[**Why Persona?**](#-why-this-skill-exists-killing-helpful-assistant-bleed) · [**5-Stage Pipeline**](#️-the-5-stage-humanization-pipeline) · [**Iceberg & Repetition**](#-gold-standard-storytelling-hemingways-iceberg--the-rule-of-repetition) · [**8-Panel Blueprint**](#-the-8-panel-technical-reference-sheet-standard) · [**4 Character Showcases**](#-character-sheets--dialogue-showcases) · [**Practical Commands**](#-practical-commands--worked-example) · [**Installation**](#-installation) · [**Türkçe Rehber**](#-türkçe-özet-hikayeleştirme-ve-pratik-komut-rehberi)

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
| **Translationese / Dubbing Cadence:** Non-English characters speaking translated Silicon Valley customer-support rhythms. | **Soma-Linguistic Cultural Modules:** Deep **`TR`** (anti-dubbing Turkish), **`US`**, **`UK`**, and **`CN`** syntax geometry, micro-gestures, and banned-phrase blacklists. |
| **Single-Portrait Video Drift:** Dramatic colored lighting and missing full-body/macro ground truth cause stature, pores, eyes, and shoes to morph across cuts. | **8-Panel Technical Studio Reference Sheet:** `0–200 cm` metric height scale, 3-angle head-to-toe views, 85mm close portrait, 100mm skin/eye/hairline macros, and 4-material color palette. |

---

## ⚙️ The 5-Stage Humanization Pipeline

```mermaid
flowchart LR
    S1["Stage 1<br/>Reverse Questionnaire<br/>(Irritations & Camera Armor)"] --> S2["Stage 2<br/>12 Jungian Archetypes<br/>(Mask vs. Shadow + Custom Bend)"]
    S2 --> S3["Stage 3<br/>Regional Calibration<br/>(TR Deep / US / UK / CN)"]
    S3 --> S4["Stage 4<br/>8-Panel Studio Sheet<br/>(cm Scale · Full-Body · Macros)"]
    S4 --> S5["Stage 5<br/>Iceberg & Repetition Story<br/>(1/8 Subtext & 3-Beat Callback)"]
```

| Stage | Reference Module | What It Engineers |
|---|---|---|
| **Stage 1** | [`reverse-questionnaire.md`](references/reverse-questionnaire.md) | **Reverse Personality Questionnaire:** Replaces MBTI/Big-Five flattery with 7 friction prompts—petty domain irritations, red-light camera defenses, 0.8s cognitive stall habits, blind spots, and hard lexicon boundaries. |
| **Stage 2** | [`jungian-archetypes.md`](references/jungian-archetypes.md) | **12 Jungian Archetypes + Shadow + Custom Bending:** Maps the collision between **Persona (Camera Mask)** and **Shadow (Involuntary Leak)**, applying a **15%–35% Secondary Archetype Bend** and an exact conditional **Leak Trigger**. |
| **Stage 3** | [`regional-modules.md`](references/regional-modules.md) | **Cultural Soma-Linguistic Calibration:** Deep **`TR`** (priority anti-dubbing Turkish), **`US`**, **`UK`**, and **`CN`** speech geometry, rationed discourse particles, gaze-break mechanics, and anti-AI-slop blacklists. |
| **Stage 4** | [`character-sheet-template.md`](references/character-sheet-template.md) | **8-Panel Technical Studio Reference Sheet:** Architectural drafting layout (`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`) with metric `cm` height ruler, 3 full-body views, close portrait, skin/eye/hairline macros, and 4-material palette. |
| **Stage 5** | [`storytelling-gold-standard.md`](references/storytelling-gold-standard.md) | **Hemingway Iceberg & Rule-of-Repetition Storytelling:** Splits `7/8` omitted emotional mass from `1/8` spoken surface, locks a plain **Lexical Anchor**, drives a **3-Beat Shifted Callback**, and outputs time-coded video/VO scripts + I2V prompts. |

---

## 🧊 Gold-Standard Storytelling: Hemingway's Iceberg & The Rule of Repetition

Even a visually photorealistic character sounds fake if the script explains its own feelings. Read the complete specification in [`references/storytelling-gold-standard.md`](references/storytelling-gold-standard.md).

### 1. Hemingway's Iceberg Architecture (`1/8` Spoken · `7/8` Omitted)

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

- **The 4 Omission Knives:** `persona` systematically deletes (1) named emotions (*"I was heartbroken / passionate"*), (2) resume credentials (*"With my 20 years of experience..."*), (3) moral summary sentences at the end, and (4) abstract adjectives—displacing unspoken emotion onto how the character touches a physical prop.

### 2. The Gold-Standard Rule of Repetition (*Tekrar Kuralı*)
LLMs are trained to cycle through synonyms (*"rehearsed → prepared → practiced → memorized"*), which immediately signals synthetic prose. Real human speech under emotional pressure repeats **one plain concrete anchor word** across a **3-Beat Dramatic Curve**:
1. **Beat 1 — The Plant:** Introduces a concrete word, number, or prop action casually on the `1/8` surface.
2. **Beat 2 — The Friction:** Hammers that exact word again—without synonym-swapping—as Shadow tension rises.
3. **Beat 3 — The Shifted Callback:** Repeats (or negates) the exact anchor word one final time at the close so its emotional meaning **flips**, ending the video immediately without a didactic wrap-up.

### Annotated Storytelling Walkthrough (`SUBJECT OO-57` — Oya Opuslugil)
*Topic: A 22-year-old actor auditioning for a play.*
- **Submerged `7/8` *(Strictly Omitted)*:** *Oya remembers being broke and terrified at 22; over-rehearsed conservatory polish breaks her heart because she knows it's armor hiding fear of rejection.*
- **Visible `1/8` + Lexical Anchor:** *A crushed diner napkin in the kid's fist + the repeated anchor verb **`rehearsed`** (**`ezberlemiş`**).*

| ❌ Standard AI Story (*Exposition Dump + Synonym Slop*) | ✅ `persona` Iceberg + Rule-of-Repetition Story (*Oya Opuslugil*) |
|---|---|
| *"Yesterday a young actor came to audition. With my thirty years as a dramaturg, I saw he was hiding deep anxiety behind excessive preparation. His delivery was stiff, mechanical, and overly practiced. When he finally relaxed and showed authentic vulnerability, it reminded me that true art comes from human imperfection."* | **English:** *"Twenty-two-year-old kid walked into auditions yesterday. He'd **rehearsed** how to open the door. He'd **rehearsed** how to sit on the folding chair—even **rehearsed** which syllable to stop smiling on. `[pauses 0.5s behind red glasses, rotates chunky silver ring once]` I stopped him. Said, 'What's that crushed in your fist?' Kid had been squeezing a diner napkin in his pocket so hard his knuckles were white... `[voice softens half a step]` The very first sentence he said while setting that napkin on the table? He hadn't **rehearsed** that one. That's where the scene started."*<br/><br/>**Turkish (`TR`):** *"Dün yirmi iki yaşında bir çocuk geldi seçmeye... Kapıdan girişini **ezberlemiş**. Sandalyeye oturuşunu **ezberlemiş**, gülüşünün hangi kelimede biteceğini bile **ezberlemiş** çocuk. `[kırmızı gözlüğünün arkasından yarım saniye susar, gümüş yüzüğünü çevirir]` Dedim ki, 'Dur—baştan alma. Cebindeki ne o buruşuk?' Büfeden aldığı peçeteyi silgi gibi sıkmış avucunda, parmakları bembeyaz... `[sesi yarım ton yumuşar]` İşte o peçeteyi masaya koyarken söylediği ilk cümle var ya—onu **ezberlememiş** bak. Orada başladı oyun."* |

---

## 📐 The 8-Panel Technical Reference Sheet Standard

Every character sheet generated by `persona` follows a strict architectural drafting grid (`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`) engineered to eliminate multi-shot video hallucination across **stature (`cm`), 360° wardrobe, micro-expression, skin pores, iris fibers, hairline, and material palette**:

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
*(Full dossiers & prompts: [`examples/sample-tr-character.md`](examples/sample-tr-character.md) and [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md)).*

### 1. Kuzey Karbonlu (`SUBJECT KK-31`) — `Creator [65%] × Jester [35%]`
*31 · `174 cm` · Embedded Systems Engineer & Indie Hardware Tinkerer · Kadıköy, Istanbul · Full 5-Stage Walkthrough: [`examples/sample-tr-character.md`](examples/sample-tr-character.md)*

<img src="assets/tablo-kuzey-karbonlu.png" alt="REFERENCE SHEET: SUBJECT KK-31 — Kuzey Karbonlu" width="100%" />

- **Iceberg `7/8` (Omitted):** Turned down lucrative SaaS bloatware jobs out of engineering pride; stayed awake till 5 a.m. coding a free offline bypass because subscription thermostats rip off ordinary families.
- **Iceberg `1/8` + Repetition Anchor (`"kırk satır"` / `"forty lines"`):**
  > **TR:** *"Kutunun üstüne 'Derin Öğrenme Tabanlı Akıllı Termostat' basmışlar... `[yukarı-sola bakar, Rubik küpünü bir tık çevirir]` Dün gece uyku tutmadı, söktüm firmware'ini—bildiğin tek dosya, **kırk satır** `if-else` yazmışlar. Koca kutunun içinde toplam **kırk satır** bak. Ve o **kırk satır** çalışsın diye her ay dokuz dolar bulut kirası kesiyorlar. Sabah beş gibi lokal yamasını attım GitHub'a—**on iki satır** falan tuttu, internetsiz çalışıyor."*  
  > **EN:** *"They printed 'Deep-Learning Autonomous Smart Thermostat' on the box... `[glances up-left behind clear frames, clicks Rubik's cube once]` Couldn't sleep last night, dumped the firmware—it's literally one file, **forty lines** of `if-else`. Inside that whole box, **forty lines**. And just so those **forty lines** can run, they bill you nine bucks a month for the cloud. Pushed a local patch to GitHub around 5 a.m.—took **twelve lines**, runs offline."*

---

### 2. Neriman Neonzade (`SUBJECT NN-34`) — `Ruler [70%] × Outlaw [30%]`
*34 · `176 cm` · Independent Brand Culture Critic & Ex-Network Creative Director · Beyoğlu / London · Dossier: [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md)*

<img src="assets/tablo-neriman-neonzade.png" alt="REFERENCE SHEET: SUBJECT NN-34 — Neriman Neonzade" width="100%" />

- **Persona × Shadow:** Architectural stillness (`Petrol Blue` sharp-shouldered blazer, single asymmetric `Gold` earring, bleached pixie with dark roots in `Panel 07`) masking razor-dry impatience with design-by-committee cowardice.
- **Spoken Monologue (`EN` & `TR`):**
  > **EN:** *"Six months of consultancy fees, four focus groups, and they killed a ninety-year-old serif crest to look like... `[0.4s pause, slight left-brow arch]` ...a mid-tier oat-milk startup. That's not minimalism. That's a committee too scared to have a silhouette."*  
  > **TR:** *"Altı ay ajans toplantısı, dört fokus grup... doksan yıllık logoyu silip yerine koydukları şeye bak: `[yarım saniye susar, sol kaşı hafif kalkar]` bildiğin fason yulaf sütü kutusu. Minimalizm falan değil bu—imza atmaktan korkan yönetim kurulu estetiği."*

---

### 3. Hikmet Febiloğlu (`SUBJECT HF-68`) — `Sage [75%] × Rebel Wit [25%]`
*68 · `193 cm` · Retired Comparative Philologist, Lexicographer & Archivist · Kuzguncuk, Istanbul · Dossier: [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md)*

<img src="assets/tablo-hikmet-febiloglu.png" alt="REFERENCE SHEET: SUBJECT HF-68 — Hikmet Febiloğlu" width="100%" />

- **Persona × Shadow:** Towering `193 cm` old-world courtesy (`Forest Tweed` three-piece suit, brass fountain pen in breast pocket), lowering his chin 4° to peer *over* `Antique Gold` wire spectacles before dismantling fake internet quotes.
- **Spoken Monologue (`TR` & `EN`):**
  > **TR:** *"Geçen gün yine bir yerde okudum—güya bu sözü Ahmet Hamdi söylemiş... `[çenesini hafif eğip altın gözlüğünün üstünden bakar]` Azizim, Tanpınar o cümleyi görse kahvesini yarım bırakır, kalkar eve giderdi. İnternette altına imza bulunamayan her yetim cümleyi rahmetliye evlatlık veriyorlar."*  
  > **EN:** *"I saw that quotation shared forty thousand times yesterday—attributed, inevitably, to Borges. `[peers over his gold wire spectacles, faint dry smile]` My dear friend, if Borges had written a sentence that sentimental, he would have burned his own library. Every orphan platitude on the internet eventually claims a dead poet as its father."*

---

### 4. Oya Opuslugil (`SUBJECT OO-57`) — `Magician [70%] × Caregiver [30%]`
*57 · `160 cm` · Veteran Theater Dramaturg, Acting Coach & Ceramicist · Cihangir, Istanbul · Dossier: [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md)*

<img src="assets/tablo-oya-opuslugil.png" alt="REFERENCE SHEET: SUBJECT OO-57 — Oya Opuslugil" width="100%" />

- **Persona × Shadow:** Grounded `160 cm` safe-harbor warmth (`Terracotta` geometric knit, chunky `Silver` rings across both hands, `Signal Red` round spectacles) paired with immediate intolerance for rehearsed vocal masks.
- **Spoken Monologue (`EN` & `TR`):**
  > **EN:** *"Why does your spine turn into a broomstick the second the red light comes on? `[tilts head 5 degrees behind red frames]` Seriously—who are we auditioning that news-anchor voice for? You're tired. Let your voice crack a little, lose the verb halfway through... give the person watching an actual human being to sit across from."*  
  > **TR:** *"Kayıt ışığı yandığı saniye niye spiker gibi dikleşiyorsun mesela? `[başını hafif yana eğer, kırmızı gözlüğünün arkasından gülümser]` Yok yani, kime satıyoruz o sesi şu an? Yorulmuşsun işte, sesin çatallansın biraz, cümlenin sonunu unut—bırak da karşıdaki insan konuştuğunu anlasın canım."*

---

## ⚡ Practical Commands & Worked Example

`persona` includes a built-in **Quick Command Router** inside [`SKILL.md`](SKILL.md#practical-quick-commands-command-router) so you don't have to write long meta-prompts. Use any command below in English or Turkish:

| Command (EN / TR) | Best For | What `persona` Outputs |
|---|---|---|
| **`/persona new <brief>`**<br/>`/persona oluştur <özet>` | Creating a brand-new character & monologue in one shot | Full **Stages 1 → 5** dossier: Reverse Questionnaire table, Jungian Bend, Regional Codes, 8-Panel `REFERENCE SHEET` prompt, and Iceberg + Repetition video script. |
| **`/persona interview [idea]`**<br/>`/persona anket [fikir]` | Co-designing a character interactively step by step | Asks you the **4 Core Reverse Personality Questions** first, waits for your answers, then builds Stages 2–5 around them. |
| **`/persona story <char> \| <topic>`**<br/>`/persona hikaye <karakter> \| <konu>` | Writing an unforgettable 30s–60s video story | Builds the **Hemingway Iceberg Map (`7/8` omitted vs `1/8` spoken)** + **3-Beat Rule of Repetition (`Plant → Friction → Shifted Callback`)** + time-coded script. |
| **`/persona humanize <draft>`**<br/>`/persona insancıllaştır <metin>` | Fixing a stiff ChatGPT / translated / corporate script | Cuts `7/8` exposition dumps, strips banned AI phrases, adds **Lexical Anchor Repetition** & somatic cues, and shows a **Before vs. After** diff. |
| **`/persona sheet <character>`**<br/>`/persona tablo <karakter>` | Visual character continuity only | Outputs the copy-paste **8-Panel `REFERENCE SHEET: SUBJECT XX-##`** prompt (`cm` ruler, 3 full-body views, portrait, skin/eye/hairline macros, 4-swatch palette). |
| **`/persona bend <A> x <B> [twist]`**<br/>`/persona bük <A> x <B> [kısıt]` | Experimenting with psychological tension | Maps a custom Jungian hybrid (e.g., `Caregiver x Outlaw`) with Persona Mask, Shadow, and exact on-camera **Leak Trigger**. |

---

### Step-by-Step Worked Example: Using `/persona story`

**1. What You Type Into Your Agent:**
```text
/persona story 52-year-old retired marine mechanic in Izmir (TR module, Creator x Everyman, 179 cm) | Why he refused to sell his late partner's rusty torque wrench to a collector
```

**2. What `persona` Computes Behind the Scenes & Delivers:**
- **Iceberg `7/8` *(Kept Under Water — Never Spoken)*:** *His workshop partner İsmail died two winters ago; selling the wrench feels like admitting the boatyard era is truly over, even though he needs the rent money.*
- **Iceberg `1/8` *(Spoken Surface)* + Lexical Anchor (`"ayar"` / `"calibration"`):**
  - **Beat 1 (Plant):** Mentions the collector offered good cash for an old German wrench whose **calibration (`ayarı`)** is two millimeters off.
  - **Beat 2 (Friction):** Repeats **`ayarı bozuk`** (*"its calibration's off"*) twice while wiping grease off his thumb—claiming he couldn't sell a faulty tool in good conscience.
  - **Beat 3 (Shifted Callback):** Glances at the empty hook above the second bench and mutters quietly: *"Hem onun elinin **ayarına** alışık o... başkasının elinde sıyırır şimdi civatayı. Dursun."* (*"Besides, it's used to the **calibration** of his hand... it'd strip the bolt in someone else's grip. Let it stay."*) — **Zero mention of grief or death; the viewer feels 100% of the submerged `7/8`.**

---

## 📦 Installation

`persona` follows the open `SKILL.md` specification and works natively with **Claude Code**, **Antigravity**, **Gemini CLI**, **Cursor**, **Windsurf**, and **OpenAI Codex**.

### Option 1: Install via `skills` CLI (Recommended)
```bash
npx skills add canerapis/Persona-Skill
```

### Option 2: Clone Directly into Your Agent's Skills Directory
```bash
# Claude Code (Global)
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Antigravity / Gemini CLI
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona

# Project-scoped (.claude or .agents)
git clone https://github.com/canerapis/Persona-Skill.git .claude/skills/persona
```

---

## 🗂️ Repository Architecture

```text
persona/
├── SKILL.md                                  # Core skill directive + Practical Commands Router + 5-Stage Workflow
├── README.md                                 # Full guide, Iceberg/Repetition storytelling, 4 showcases, TR guide
├── LICENSE                                   # MIT Open-Source License
├── .gitignore                                # Clean workspace ignore rules
├── assets/
│   ├── hero-banner.jpg                       # Editorial banner (Synthetic Mask -> Shadow Human)
│   ├── tablo-kuzey-karbonlu.png              # 8-Panel Reference Sheet: SUBJECT KK-31 (174 cm, Creator x Jester)
│   ├── tablo-neriman-neonzade.png            # 8-Panel Reference Sheet: SUBJECT NN-34 (176 cm, Ruler x Outlaw)
│   ├── tablo-hikmet-febiloglu.png            # 8-Panel Reference Sheet: SUBJECT HF-68 (193 cm, Sage x Rebel Wit)
│   └── tablo-oya-opuslugil.png               # 8-Panel Reference Sheet: SUBJECT OO-57 (160 cm, Magician x Caregiver)
├── references/
│   ├── reverse-questionnaire.md              # Stage 1: 7 Reverse Personality prompts & user constraint locks
│   ├── jungian-archetypes.md                 # Stage 2: 12 Jungian Archetypes + Shadow + Persona conflict matrix
│   ├── regional-modules.md                   # Stage 3: TR (deep/priority), US, UK, CN speech & gesture codes
│   ├── character-sheet-template.md           # Stage 4: 8-panel REFERENCE SHEET blueprint (cm scale, macros, palette)
│   └── storytelling-gold-standard.md         # Stage 5: Hemingway Iceberg (1/8 vs 7/8) & Rule of Repetition engine
└── examples/
    ├── sample-tr-character.md                # Full 5-stage dossier + Iceberg/Repetition breakdown (SUBJECT KK-31)
    └── character-ensemble-dossiers.md        # Full dossiers, 8-panel prompts & bilingual scripts (NN-34, HF-68, OO-57)
```

---

## 🇹🇷 Türkçe Özet, Hikayeleştirme ve Pratik Komut Rehberi

### `persona` Neyi Çözer?
Yapay zeka ile üretilen video karakterleri (Veo 3, Sora, Kling, Runway, HeyGen, ElevenLabs) görsel açıdan ne kadar keskin olursa olsun; **"Yardımsever Asistan Sızıntısı"**, **"Dublaj Türkçesi"**, **her duyguyu açıkça söyleyen sığ metinler** ve planlar arası **görsel kimlik kayması** yüzünden ilk üç saniyede yapaylığını ele verir.

`persona`, karakterleri sıfırdan psikolojik derinlik, stüdyo tutarlılığı ve edebî altın standart hikayeleştirme ile inşa eden 5 aşamalı açık kaynaklı bir **Agent Skill** sistemidir:

1. **Ters Kişilik Anketi (`Stage 1`):** Karakteri klasik testlerdeki olumlu sıfatlarla değil; mesleki tahammülsüzlükleri, kamera ışığı yandığında taktığı savunma kalkanı ve kelime ararken yaptığı `0.8` saniyelik duraksama alışkanlıklarıyla geriye doğru kurar.
2. **12 Jung Arketipi + Gölge (Shadow) Bükme (`Stage 2`):** Dışarıya gösterilen **Maske (Persona)** ile sabrı taştığında sızan **Gölge (Shadow)** çatışmasını kurar; ana arketipi kullanıcının özel isteğiyle `%15–%35` oranında ikincil bir arketiple büker.
3. **Derin Kültürel Kalibrasyon (`Stage 3`):** Öncelikli **`TR`** modülü ile *"Günün sonunda"*, *"Harika bir soru!"*, *"Hadi derinlemesine inceleyelim"* gibi dublaj kalıplarını yasaklar; devrik cümleleri, göz kaçırmaları ve mikro-jestleri metne işler.
4. **8 Panelli Teknik Stüdyo Karakter Referans Sayfası (`Stage 4`):** `REFERENCE SHEET: SUBJECT {KOD}-{YAŞ}` standardında; sol kenarda **`0–200 cm` boy cetveli**, **3 açı tam boy** (`Ön`, `Sağ Profil`, `Arka`), **geniş yakın ön portre**, **100mm makro cilt dokusu**, **makro göz**, **saç kesimi/saç çizgisi** ve **4'lü materyal renk paleti** promptu üretir.
5. **Altın Standart Hikayeleştirme — Hemingway Buzdağı & Tekrar Kuralı (`Stage 5`):**
   - **Hemingway Buzdağı Metaforu (`1/8` Görünen · `7/8` Suyun Altı):** Karakterin travması, gururu, özlemi veya ana fikri (`7/8`) **asla karakterin ağzından açıkça söylenmez**; yalnızca ajanın alt metin haritasında tutulur. Kameraya yansıyan `1/8`'lik kısımda ise somut bir nesne, tek bir sayı, yarım saniyelik bakış kaçırma ve söylenemeyen cümlenin boşluğu vardır.
   - **Tekrar Kuralı Altın Standardı (*Kelime Çapası + 3 Adımlı Dönüşümlü Tekrar*):** Yapay zekanın eş anlamlı kelimelerle yaptığı yapay tekrarı yasaklar. Bunun yerine tek bir somut **çapa kelime** seçilir: **1. Adım (Ekim)** kelimenin doğalca bırakılması, **2. Adım (Sürtünme)** gerilim yükselirken aynı kelimenin eş anlamlıya kaçmadan vurulması, **3. Adım (Dönüşümlü Yankı)** finalde aynı kelimenin ters yüz edilmiş duygusal anlamla tekrar edilip videonun aniden bitirilmesi (*Örn: Oya Opuslugil'in seçme hikayesindeki `ezberlemiş → ezberlemiş → ezberlemiş → onu ezberlememiş bak` kurgusu*).

### Pratik Türkçe Komutlar (Kopyala & Kullan)

Skill kurulduktan sonra ajanınıza doğrudan şu kısa komutlarla seslenebilirsiniz:

```text
# 1. Tek satırdan uçtan uca karakter + 8 panelli tablo + Buzdağı hikayesi üret:
/persona oluştur 45 yaşında İzmirli acil veterineri (168 cm), şefkatli Caregiver ama forum okuyup tedaviyi geciktiren hayvan sahiplerine karşı sabırsız Ruler bükmesiyle

# 2. Etkileşimli Ters Kişilik Anketi ile adım adım karakter tasarla:
/persona anket Siber güvenlik serimiz için sunucu karakter

# 3. Hemingway Buzdağı (1/8) ve Tekrar Kuralı ile kamera önü hikaye yazdır:
/persona hikaye Kuzey Karbonlu (KK-31) | Babasından kalan bozuk multimetreyi neden çöpe atamadığı

# 4. Robotik / ChatGPT kokan hazır bir metni insancıllaştır:
/persona insancıllaştır "Merhaba arkadaşlar! Bugün sizlerle kahve demlemenin püf noktalarını derinlemesine inceleyeceğiz..."

# 5. Sadece 8 panelli teknik stüdyo karakter referans sayfası promptu al:
/persona tablo 62 yaşında emekli harita mühendisi, 184 cm, kır saçlı, kemik gözlüklü, haki keten ceketli
```

---

## 🤝 Contributing & License

Contributions for additional regional modules (`JP`, `DE`, `FR`, `KR`, `LATAM`) and new `REFERENCE SHEET` character dossiers are welcome. Released under the [MIT License](LICENSE).
