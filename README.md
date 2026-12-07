<div align="center">

<img src="assets/hero-banner.jpg" alt="Persona — Humanizing AI Video Characters via Jungian Shadow & 8-Panel Technical Studio Reference Sheets" width="100%" />

# `persona`

**An Open-Source Agent Skill for Humanizing AI Video Characters**  
*Reverse Personality Questionnaire · 12 Jungian Archetypes + Shadow Bending · Cultural Soma-Linguistics (`TR` / `US` / `UK` / `CN`) · 8-Panel Technical Studio Reference Sheets · Anti-Didactic Video & Voiceover Dialogues*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![Video Pipelines](https://img.shields.io/badge/Ready_For-Veo_3_%7C_Sora_%7C_Kling_%7C_Runway_%7C_ElevenLabs-2563eb?style=flat-square)](#-character-sheets--dialogue-showcases)
[![Regional Modules](https://img.shields.io/badge/Modules-TR_(Deep)_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-d97706?style=flat-square)](LICENSE)

[**Why Persona?**](#-why-this-skill-exists-killing-helpful-assistant-bleed) · [**5-Stage Pipeline**](#️-the-5-stage-humanization-pipeline) · [**8-Panel Blueprint**](#-the-8-panel-technical-reference-sheet-standard) · [**4 Character Showcases**](#-character-sheets--dialogue-showcases) · [**Installation**](#-installation) · [**Prompt Recipes**](#-usage--prompt-recipes) · [**Türkçe Özet**](#-türkçe-özet-ve-hızlı-rehber)

</div>

---

## 🧠 Why This Skill Exists: Killing *"Helpful Assistant Bleed"*

Modern AI video generators (**Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen**) can render individual eyelashes, yet almost every AI-generated character exposes itself as synthetic within three seconds of speaking.

The failure isn't pixel count—it's **Helpful Assistant Bleed** combined with **Visual Continuity Drift**:

| What Default AI Prompting Produces ❌ | What `persona` Engineers Instead ✅ |
|---|---|
| **Didactic LLM Speech:** Symmetrical essays read aloud (*"Hey everyone! Today we're diving deep into..."*, *"It's not just X—it's Y"*). | **Lived-In Cognitive Speech:** *In medias res* openings, 0.5s lexical searches, aborted clauses, gaze breaks while thinking, and understated subtext. |
| **Flat Trait Adjectives:** Prompting *"smart, friendly 30-year-old engineer"* collapses into stock-photo smiles and zero inner life. | **Reverse Friction + Jungian Shadow:** Built backward from petty domain irritations, red-light camera armor (**Persona Mask**), and involuntary **Shadow Leaks**. |
| **Translationese / Dubbing Cadence:** Non-English characters speaking translated Silicon Valley customer-support rhythms. | **Soma-Linguistic Cultural Modules:** Deep **`TR`** (anti-dubbing Turkish), **`US`**, **`UK`**, and **`CN`** syntax geometry, micro-gestures, and banned-phrase blacklists. |
| **Single-Portrait Video Drift:** Dramatic colored lighting and missing full-body/macro ground truth cause faces, stature, skin pores, and shoes to morph across cuts. | **8-Panel Technical Studio Reference Sheet:** `0–200 cm` metric height scale, 3-angle head-to-toe views, 85mm close portrait, 100mm skin/eye/hairline macros, and 4-material color palette. |

---

## ⚙️ The 5-Stage Humanization Pipeline

```mermaid
flowchart LR
    S1["Stage 1<br/>Reverse Questionnaire<br/>(Irritations & Camera Armor)"] --> S2["Stage 2<br/>12 Jungian Archetypes<br/>(Mask vs. Shadow + Custom Bend)"]
    S2 --> S3["Stage 3<br/>Regional Calibration<br/>(TR Deep / US / UK / CN)"]
    S3 --> S4["Stage 4<br/>8-Panel Studio Sheet<br/>(cm Scale · Full-Body · Macros)"]
    S4 --> S5["Stage 5<br/>Anti-Didactic Dialogue<br/>(Hesitations & I2V Prompts)"]
```

### Stage 1 — Reverse Personality Questionnaire ([`reverse-questionnaire.md`](references/reverse-questionnaire.md))
Standard personality tests (MBTI, Big Five, Enneagram) measure how people *idealize* themselves. `persona` interviews—or autonomously infers from a brief—**7 Reverse Friction Prompts**:
1. **Petty Irritation Trigger:** The minor inaccuracy or cliché in their field that immediately tests their patience.
2. **Camera-On Defense (The Mask):** The subtle armor or prop they use during the first 10 seconds of recording so they don't feel like a TV presenter.
3. **Cognitive Stall Habit:** Where their eyes move and how they stall for 0.8s when rejecting a lazy first word.
4. **Unflattering Blind Spot:** The non-heroic quirk close friends tease them about.
5. **Tactile & Bodily History:** Stature, posture asymmetry, eyewear habits, callouses, or fidget objects visible with the sound muted.
6. **Secret Soft Spot:** What unexpectedly disarms their skepticism and drops their voice half an octave.
7. **"Never In A Million Years" Lexicon:** Buzzwords they would rather walk off set than say aloud.

### Stage 2 — 12 Jungian Archetypes, Shadow & Custom Bending ([`jungian-archetypes.md`](references/jungian-archetypes.md))
Pure archetypes feel mythic rather than human. `persona` maps every character onto a **Triadic Conflict Engine**:
- **Primary Jungian Drive (65%–80%):** *Innocent, Everyman, Hero, Caregiver, Explorer, Outlaw, Lover, Creator, Jester, Sage, Magician,* or *Ruler*.
- **Secondary Custom Bend (20%–35%):** Bends the primary archetype with a contrasting modifier or explicit user twist (e.g., `Ruler × Outlaw`, `Creator × Jester`, `Sage × Rebel Wit`, `Magician × Caregiver`).
- **Exact Leak Trigger:** Defines the precise conversational beat where the composed **Persona Mask** cracks and the repressed **Shadow** leaks into posture and syntax.

### Stage 3 — Cultural Soma-Linguistic Calibration ([`regional-modules.md`](references/regional-modules.md))
Locks speech rhythm, rationed discourse particles, ocular gaze-break habits, and strict **Anti-AI-Slop Blacklists**:
- **`TR` (Turkey — Deep Priority Module):** Eliminates *"Dublaj Türkçesi"* (*"Günün sonunda"*, *"Harika bir soru!"*, *"Oyun değiştirici"*). Enforces pronoun-dropping, natural *devrik* (inverted) post-verbal qualifiers, 2mm upward chin-tilt micro-negations, closed-mouth nasal exhales before disagreement, and grounded urban/craft registers.
- **`US` (United States):** Regional cadences (East Coast rapid directness, Pacific Northwest deadpan, Midwest pragmatism), mid-clause restarts, contrastive *"yeah, no"*, anti-infomercial rules.
- **`UK` (United Kingdom):** Weaponized understatement (*litotes*), hedging pivots (*"right, well—broadly"*), low-amplitude facial restraint.
- **`CN` (Mandarin / China):** Rejects stiff broadcast-anchor voice (*拒绝播音腔*) in favor of grounded post-work realism (*班味*), natural particles (*其实吧*, *怎么说呢*), and restrained physical amplitude.

### Stage 4 — 8-Panel Technical Studio Reference Sheet ([`character-sheet-template.md`](references/character-sheet-template.md))
Generates a precision multi-scale character blueprint prompt (`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`) for image engines (**Nano Banana / Gemini Image, Flux.1 Pro, Midjourney v7**).

### Stage 5 — Natural Video & Voiceover Dialogue ([`SKILL.md`](SKILL.md#stage-5-natural-video--voiceover-dialogue-generation))
Produces a side-by-side **Robotic vs. Humanized Diagnostic Proof**, a time-coded spoken script annotated with `[Ocular / Somatic Micro-Cues]` and `(Breath / Prosody Notes)`, plus ready-to-paste **Image-to-Video Shot Prompts**.

---

## 📐 The 8-Panel Technical Reference Sheet Standard

Every character sheet generated by `persona` follows a strict architectural drafting grid designed specifically to eliminate multi-shot video hallucination across **full-body stature, 360° wardrobe, facial micro-expression, skin pores, eye pigmentation, hairline, and material palette**:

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

Below are four complete `persona` subjects spanning ages **31 to 68**, heights **160 cm to 193 cm**, and four distinct **Jungian Archetype × Shadow Bends**.  
*(Full 5-stage dossiers and copy-paste prompts: [`examples/sample-tr-character.md`](examples/sample-tr-character.md) and [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md)).*

---

### 1. Kuzey Karbonlu (`SUBJECT KK-31`) — `Creator [65%] × Jester [35%]`
*31 · `174 cm` · Embedded Systems Engineer & Indie Hardware Tinkerer · Kadıköy, Istanbul*  
*Full 5-Stage Walkthrough: [`examples/sample-tr-character.md`](examples/sample-tr-character.md)*

- **Persona Mask (`Panel 04`):** Disarming, crooked left-cheek dimpled grin behind `Crystal Clear` acetate frames; keeps a scrambled Rubik's cube in his right hand (`Panels 01–03`) so his fingers have a job on camera.
- **Shadow Leak:** *Impatient Purist & Tangential Over-Thinker.* Quoting bloated startup AI claims makes his smile vanish for 0.6s while he snaps a Rubik's layer and aborts his own sentence mid-clause.

<img src="assets/tablo-kuzey-karbonlu.png" alt="REFERENCE SHEET: SUBJECT KK-31 — Kuzey Karbonlu" width="100%" />

| ❌ Default AI Script (*Helpful Assistant Bleed*) | ✅ `persona` Humanized Dialogue (*Kuzey Karbonlu — `KK-31`*) |
|---|---|
| *"Hello friends! Today we are taking a deep dive into how AI-powered smart home thermostats work behind the scenes. At the end of the day, this game-changing technology delivers a seamless user experience. Let's explore!"* | **Turkish (`TR` Original):** *"Kutunun üstüne şey basmışlar ya, bayılıyorum ona: 'Derin Öğrenme Tabanlı Akıllı Termostat.' `[gözlüğün arkasından yukarı-sola bakar, küpü bir tık çevirir]` Dün gece uyku tutmadı, söktüm firmware'ini... Yani mimari olarak—yok ya ne mimarisi, dur kafan karışmasın: bildiğin tek dosya, kırk satır `if-else` yazmışlar. Wi-Fi gidince ev donuyor çünkü 'yapay zeka' sunucuya soracak kombiyi yakayım mı diye."*<br/><br/>**English Performance Adaptation:** *"They printed that line on the box—I love this—'Deep-Learning Autonomous Smart Thermostat.' `[glances up-left behind clear glasses, clicks Rubik's cube once]` Couldn't sleep last night, dumped the firmware... Architecturally it's—no, forget 'architecture,' wait: it's literally one file with forty lines of `if-else`. When your Wi-Fi drops, the flat freezes because the 'AI' has to ask a cloud server for permission to light the boiler."* |

---

### 2. Neriman Neonzade (`SUBJECT NN-34`) — `Ruler [70%] × Outlaw [30%]`
*34 · `176 cm` · Independent Brand Culture Critic & Ex-Network Creative Director · Beyoğlu / London*  
*Full Dossier & Sheet Prompt: [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md#1-neriman-neonzade-subject-nn-34--the-ruler-70--the-outlaw-30)*

- **Persona Mask (`Panel 04`):** Poised architectural stillness (`Petrol Blue` sharp-shouldered blazer, single asymmetric faceted `Gold` earring on left ear, bleached pixie cut with unapologetic dark roots in `Panel 07`) paired with an unintimidated, knowing half-smile.
- **Shadow Leak:** *Impatient Aesthetic Perfectionism.* Corporate design-by-committee buzzwords trigger a 15° sideways gaze break and surgical understatement.

<img src="assets/tablo-neriman-neonzade.png" alt="REFERENCE SHEET: SUBJECT NN-34 — Neriman Neonzade" width="100%" />

| ❌ Default AI Script (*Helpful Assistant Bleed*) | ✅ `persona` Humanized Dialogue (*Neriman Neonzade — `NN-34`*) |
|---|---|
| *"Today we're unpacking why modern luxury rebranding campaigns sometimes lose customer loyalty! Preserving heritage while innovating is key to brand equity. Here are three takeaways!"* | **English (`UK/International` Register):** *"Six months of consultancy fees, four focus groups, and they killed a ninety-year-old serif crest to look like... `[0.4s pause, slight left-brow arch, glances off-lens]` ...a mid-tier oat-milk startup. That's not minimalism. That's a committee too scared to have a silhouette."*<br/><br/>**Turkish (`TR` Agency Register):** *"Altı ay ajans toplantısı, dört fokus grup... doksan yıllık logoyu silip yerine koydukları şeye bak: `[yarım saniye susar, sol kaşı hafif kalkar]` bildiğin fason yulaf sütü kutusu. Minimalizm falan değil bu—imza atmaktan korkan yönetim kurulu estetiği."* |

---

### 3. Hikmet Febiloğlu (`SUBJECT HF-68`) — `Sage [75%] × Rebel Wit [25%]`
*68 · `193 cm` · Retired Comparative Philologist, Lexicographer & Archivist · Kuzguncuk, Istanbul*  
*Full Dossier & Sheet Prompt: [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md#2-hikmet-febiloğlu-subject-hf-68--the-sage-75--ironic-rebel-wit-25)*

- **Persona Mask (`Panel 04`):** Towering `193 cm` old-world courtesy in a three-piece `Forest Tweed` suit with an antique brass fountain pen in his breast pocket (`Panel 01`), lowering his chin 4° to peer gently *over* `Antique Gold` wire spectacles.
- **Shadow Leak:** *Elegiac Pedantry.* Fabricated internet quotes and butchered etymology draw a slow nasal inhale and lethal velvet irony.

<img src="assets/tablo-hikmet-febiloglu.png" alt="REFERENCE SHEET: SUBJECT HF-68 — Hikmet Febiloğlu" width="100%" />

| ❌ Default AI Script (*Helpful Assistant Bleed*) | ✅ `persona` Humanized Dialogue (*Hikmet Febiloğlu — `HF-68`*) |
|---|---|
| *"Welcome dear viewers! Today we will examine the historical origins of words and why verifying literary quotes on social media matters for accurate communication!"* | **Turkish (`TR` Archivist Register):** *"Geçen gün yine bir yerde okudum—güya bu sözü Ahmet Hamdi söylemiş... `[çenesini hafif eğip altın gözlüğünün üstünden kameraya bakar, bıyığının kenarı belli belirsiz kıvrılır]` Azizim, Tanpınar o cümleyi görse kahvesini yarım bırakır, kalkar eve giderdi. İnternette altına imza bulunamayan her yetim cümleyi rahmetliye evlatlık veriyorlar."*<br/><br/>**English (`UK` Archival Register):** *"I saw that quotation shared forty thousand times yesterday—attributed, inevitably, to Borges. `[lowers chin 3mm to peer over his gold wire spectacles, faint dry smile]` My dear friend, if Borges had written a sentence that sentimental, he would have burned his own library. Every orphan platitude on the internet eventually claims a dead poet as its father."* |

---

### 4. Oya Opuslugil (`SUBJECT OO-57`) — `Magician [70%] × Caregiver [30%]`
*57 · `160 cm` · Veteran Theater Dramaturg, Acting Coach & Ceramicist · Cihangir, Istanbul*  
*Full Dossier & Sheet Prompt: [`examples/character-ensemble-dossiers.md`](examples/character-ensemble-dossiers.md#3-oya-opuslugil-subject-oo-57--the-magician-70--the-caregiver-30)*

- **Persona Mask (`Panel 04`):** Grounded `160 cm` warmth wrapped in `Terracotta` geometric knitwear, chunky `Silver` rings across both hands (`Panel 01`), and `Signal Red` round spectacles—tilting her head 6° with an affectionate *"I already hear what you aren't saying"* smile.
- **Shadow Leak:** *Protective Bluntness.* Cuts straight through stiff, rehearsed "presenter voice" the instant someone hides behind corporate polish.

<img src="assets/tablo-oya-opuslugil.png" alt="REFERENCE SHEET: SUBJECT OO-57 — Oya Opuslugil" width="100%" />

| ❌ Default AI Script (*Helpful Assistant Bleed*) | ✅ `persona` Humanized Dialogue (*Oya Opuslugil — `OO-57`*) |
|---|---|
| *"To speak naturally on camera, self-confidence and vocal modulation are essential! Follow these five actionable tips to connect authentically with your audience!"* | **English (`US/Studio` Register):** *"Why does your spine turn into a broomstick the second the red light comes on? `[tilts head 5 degrees, warm perceptive half-smile behind red frames]` Seriously—who are we auditioning that news-anchor voice for? You're tired. Let your voice crack a little, lose the verb halfway through... give the person watching an actual human being to sit across from."*<br/><br/>**Turkish (`TR` Rehearsal Register):** *"Kayıt ışığı yandığı saniye niye spiker gibi dikleşiyorsun mesela? `[başını hafif yana eğer, kırmızı gözlüğünün arkasından gülümseyerek süzer]` Yok yani, kime satıyoruz o sesi şu an? Yorulmuşsun işte, sesin çatallansın biraz, cümlenin sonunu unut—bırak da karşıdaki insan konuştuğunu anlasın canım."* |

---

## 📦 Installation

`persona` uses the open `SKILL.md` specification and works natively across **Claude Code**, **Antigravity**, **Gemini CLI**, **Cursor**, **Windsurf**, and **OpenAI Codex**.

### Option 1: One-Command Install via `skills` CLI (Recommended)
```bash
npx skills add canerapis/Persona-Skill
```

### Option 2: Clone Directly into Your Agent's Skills Directory

**Claude Code (Global or Workspace):**
```bash
# Global availability across all projects
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Or project-scoped
git clone https://github.com/canerapis/Persona-Skill.git .claude/skills/persona
```

**Antigravity / Gemini CLI:**
```bash
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona
```

**Cursor / Windsurf / Generic Agent Workspace:**
```bash
git clone https://github.com/canerapis/Persona-Skill.git .agents/skills/persona
```

---

## 🚀 Usage & Prompt Recipes

### 1. Interactive Reverse Questionnaire Mode (Build From Scratch)
```text
Use the persona skill to build a recurring character for our documentary series on urban architecture.
Run Stage 1 interactively first—ask me the Reverse Personality Questionnaire before choosing the archetype.
```

### 2. One-Shot Build with Custom Archetype Bending (`TR` / `US` / `UK` / `CN`)
```text
/persona Build a 44-year-old emergency veterinarian in Izmir (TR module, 168 cm).
Primary archetype is Caregiver, EXCEPT bend her 30% with impatient Ruler standards whenever pet owners
delay treatment after reading forum advice. Output all 5 stages, the exact 8-panel REFERENCE SHEET prompt
(SUBJECT EV-44), and a 35-second natural spoken Turkish monologue.
```

### 3. De-Robotize an Existing AI Script + Generate Continuity Sheet
```text
Pass this stiff product script through the persona skill (UK module). Create a deadpan 39-year-old
Manchester acoustic engineer (Creator x Outlaw bend, 182 cm), generate his 8-panel technical
REFERENCE SHEET prompt, and rewrite the monologue with genuine self-corrections and gaze cues.
```

---

## 🎥 Downstream Video & Voice Production Workflow

1. **Generate the Master Sheet (Stage 4 Prompt):** Paste the Stage 4 `REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}` prompt into **Nano Banana / Gemini Image**, **Flux.1 Pro**, or **Midjourney v7** (`--ar 16:9 --style raw`).
2. **Anchor Multi-Shot Video (Veo 3 / Kling / Runway Gen-4 / Wan):**
   - For **wide or walking shots**, pass `Panels 01–03` + `Panel 08 (Color Palette)` as subject reference so height (`cm`), posture, trousers, and footwear never drift.
   - For **talking-head or close documentary shots**, pass `Panel 04 (Frontal Close-Up Portrait)` + `Panels 05–07 (Skin/Eye/Hairline Macros)` alongside the Stage 5 shot prompt so the video generator preserves pores, eyewear reflections, and asymmetric expression lines.
3. **Voiceover & Native Audio Direction (Stage 5 Script):** Feed the spoken dialogue and inline prosody/breath cues directly into **Veo 3 native audio prompts**, **ElevenLabs Voice Design**, or human voice-acting direction.

---

## 🗂️ Repository Architecture

```text
persona/
├── SKILL.md                                  # Core skill specification (YAML frontmatter + 5-stage workflow)
├── README.md                                 # Full documentation, 8-panel blueprint, 4 visual showcases, TR summary
├── LICENSE                                   # MIT Open-Source License
├── .gitignore                                # Workspace ignore rules
├── assets/
│   ├── hero-banner.jpg                       # Editorial banner (Synthetic Mask -> Shadow Human)
│   ├── tablo-kuzey-karbonlu.png              # 8-Panel Reference Sheet: SUBJECT KK-31 (174 cm, Creator x Jester)
│   ├── tablo-neriman-neonzade.png            # 8-Panel Reference Sheet: SUBJECT NN-34 (176 cm, Ruler x Outlaw)
│   ├── tablo-hikmet-febiloglu.png            # 8-Panel Reference Sheet: SUBJECT HF-68 (193 cm, Sage x Rebel Wit)
│   └── tablo-oya-opuslugil.png               # 8-Panel Reference Sheet: SUBJECT OO-57 (160 cm, Magician x Caregiver)
├── references/
│   ├── reverse-questionnaire.md              # 7 Reverse Personality prompts & user constraint lock-in rules
│   ├── jungian-archetypes.md                 # 12 Jungian Archetypes + Shadow + Persona conflict matrix & bending
│   ├── regional-modules.md                   # TR (deep/priority), US, UK, CN speech & somatic micro-gesture codes
│   └── character-sheet-template.md           # 8-panel REFERENCE SHEET blueprint (cm scale, full-body, portrait, macros)
└── examples/
    ├── sample-tr-character.md                # Complete 5-stage walkthrough: Kuzey Karbonlu (SUBJECT KK-31)
    └── character-ensemble-dossiers.md        # Complete dossiers & bilingual scripts: NN-34, HF-68 & OO-57
```

---

## 🇹🇷 Türkçe Özet ve Hızlı Rehber

### Amaç
Yapay zeka ile üretilen video karakterleri (Veo 3, Sora, Kling, Runway, HeyGen, ElevenLabs) görsel olarak ne kadar keskin olursa olsun, konuşmaya başladıkları saniye **"Yardımsever Asistan Sızıntısı" (Helpful Assistant Bleed)**, **"Dublaj Türkçesi"** (*"Günün sonunda..."*, *"Harika bir deneyim sunuyor!"*, *"Hadi derinlemesine inceleyelim!"*) ve planlar arası **görsel kimlik kayması** yüzünden inandırıcılığını kaybeder.

**`persona`**, sıfırdan psikolojik derinliği ve fiziksel sürekliliği olan AI video karakterleri inşa etmek için geliştirilmiş 5 aşamalı açık kaynaklı bir **Agent Skill** sistemidir:

1. **Ters Kişilik Anketi (`reverse-questionnaire.md`):** Karakteri klasik kişilik testlerindeki olumlu sıfatlarla değil; mesleki tahammülsüzlükleri, kayıt ışığı yandığında taktığı savunma kalkanı, kelime ararken yaptığı `0.8` saniyelik duraksama alışkanlığı ve kör noktaları üzerinden geriye doğru kurar.
2. **12 Jung Arketipi + Gölge (Shadow) + Arketip Bükme (`jungian-archetypes.md`):** Karakterin dışarıya gösterdiği **Persona (Maske)** ile yorulduğunda veya sabrı taştığında sızan **Gölge (Shadow)** arasındaki gerilimi haritalar; kullanıcının özel kısıtlarıyla ana arketipi `%20–%35` oranında ikincil bir arketiple büker.
3. **Kültürel ve Bedensel Kalibrasyon (`regional-modules.md`):** Derinleştirilmiş **`TR` (Türkiye)** modülü başta olmak üzere `US`, `UK` ve `CN` konuşma ritimlerini içerir. Yapay çeviri kokan kalıpları yasaklar; devrik cümleleri, zamir düşürmeyi, göz kaçırma anlarını ve mikro-jestleri (çene ucuyla mikro-ret, burundan kısa nefes verme, gözlük üstünden bakış) metne işler.
4. **8 Panelli Teknik Stüdyo Karakter Referans Sayfası (`character-sheet-template.md`):** Çok planlı video üretiminde tam süreklilik için `REFERENCE SHEET: SUBJECT {KOD}-{YAŞ}` standardında; sol kenarda **`0–200 cm` metrik boy cetveli**, **`01` Tam Boy Ön**, **`02` Tam Boy Sağ Profil**, **`03` Tam Boy Arka**, **`04` Yakın Ön Portre (Persona/Gölge mikro-ifadesiyle)**, **`05` Makro Cilt Dokusu**, **`06` Makro Göz Rengi**, **`07` Saç Kesimi ve Saç Çizgisi** ve **`08` 4'lü Materyal/Renk Paleti** içeren teknik stüdyo promptu üretir.
5. **Doğal Video ve Seslendirme Diyalogları:** Konuya ortasından giren (*in medias res*), kendi cümlesini yarıda kesip daha doğru kelimeyi seçen, nefes ve bakış direktifleriyle donatılmış sahici kamera önü monologları yazar.

### Hızlı Kurulum
```bash
npx skills add canerapis/Persona-Skill
# veya doğrudan Claude Code / Antigravity skills klasörüne:
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona
```

---

## 🤝 Contributing

Pull requests for additional deep regional soma-linguistic modules (e.g., `JP`, `DE`, `FR`, `KR`, `ES/LATAM`) and new `REFERENCE SHEET` character dossiers in `examples/` are welcome.

## 📄 License

Released under the [MIT License](LICENSE).
