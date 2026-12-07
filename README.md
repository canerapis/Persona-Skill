<div align="center">

<img src="assets/hero-banner.jpg" alt="Persona — Humanizing AI Video Characters via Jungian Shadow & 8-Panel Studio Sheets" width="100%" />

# `persona`

**An Open-Source Agent Skill for Humanizing AI Video Characters**  
*Reverse Personality Questionnaire · 12 Jungian Archetypes + Shadow Bending · Cultural Soma-Linguistics · 8-Panel Studio Character Sheets · Anti-Didactic Video Dialogues*

[![Agent Skill](https://img.shields.io/badge/Agent_Skill-SKILL.md-111827?style=flat-square&logo=markdown)](SKILL.md)
[![Video Pipelines](https://img.shields.io/badge/Ready_For-Veo_3_%7C_Sora_%7C_Kling_%7C_Runway_%7C_ElevenLabs-2563eb?style=flat-square)](#-character--dialogue-showcases)
[![Regional Modules](https://img.shields.io/badge/Modules-TR_(Deep)_%7C_US_%7C_UK_%7C_CN-059669?style=flat-square)](references/regional-modules.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-d97706?style=flat-square)](LICENSE)

[**5-Stage Workflow**](#-the-5-stage-humanization-pipeline) · [**Visual & Dialogue Showcases**](#-character--dialogue-showcases) · [**Installation**](#-installation) · [**Prompt Examples**](#-usage--trigger-examples) · [**Türkçe Özet**](#-türkçe-özet-turkish-summary)

</div>

---

## Why This Skill Exists: Killing *"Helpful Assistant Bleed"*

AI video models (**Veo 3, Sora, Kling, Runway Gen-4, Wan, HeyGen**) can now render individual skin pores, yet 95% of AI-generated characters still feel unmistakably synthetic within three seconds.

The root cause isn't rendering fidelity—it's **Helpful Assistant Bleed**:
1. **Didactic LLM Cadence:** Characters speak in symmetrical paragraphs, relentless thesis statements (*"Today we're diving deep into..."*, *"It's not just X—it's Y"*), and frictionless customer-support enthusiasm.
2. **Adjective Prompting Collapse:** Prompting `"friendly, smart 35-year-old craftsman"` gives an LLM zero internal tension, producing stock-footage smiles and unbroken teleprompter eye contact.
3. **Multi-Shot Identity Drift:** Generating video shots from a single dramatic portrait bakes colored shadows into bone structure and leaves video models guessing at side profiles, back-of-head hairlines, irritation micro-expressions, and hand habits.

**`persona` fixes all three at the root.** Instead of affirmative personality labels (MBTI / Big Five), it constructs characters backward from **involuntary friction, defensive camera masks, and Jungian Shadow leaks**, calibrates regional speech and body codes, locks visual continuity with an **8-Panel Technical Studio Reference Sheet**, and writes hesitant, self-correcting, lived-in spoken dialogue.

---

## ⚙️ The 5-Stage Humanization Pipeline

```mermaid
flowchart LR
    S1["1. Reverse Questionnaire<br/>(Petty Irritations & Defenses)"] --> S2["2. Jungian Triadic Matrix<br/>(Mask vs. Drive vs. Shadow + Bend)"]
    S2 --> S3["3. Regional Calibration<br/>(TR Deep / US / UK / CN Codes)"]
    S3 --> S4["4. 8-Panel Studio Sheet<br/>(18% Gray · 85mm · Micro-Expressions)"]
    S4 --> S5["5. Lived-In Video Dialogue<br/>(Self-Corrections & Somatic Cues)"]
```

| Stage | Module | What It Engineers |
|---|---|---|
| **Stage 1** | [`reverse-questionnaire.md`](references/reverse-questionnaire.md) | **Reverse Personality Questionnaire:** Replaces generic traits with 7 high-friction prompts—petty domain irritations, red-light camera defenses, 0.8s cognitive stall habits, unflattering blind spots, and hard lexicon boundaries. |
| **Stage 2** | [`jungian-archetypes.md`](references/jungian-archetypes.md) | **12 Jungian Archetypes + Shadow + Custom Bending:** Maps the collision between **Persona (Camera Mask)** and **Shadow (Involuntary Leak)**, then applies a **15%–35% Secondary Archetype Bend** tailored to custom user twists. |
| **Stage 3** | [`regional-modules.md`](references/regional-modules.md) | **Soma-Linguistic Cultural Calibration:** Deep **`TR`** (priority anti-dubbing Turkish module), **`US`**, **`UK`**, and **`CN`** speech geometry, rationed discourse particles, gaze-break mechanics, micro-gestures, and anti-AI-slop blacklists. |
| **Stage 4** | [`character-sheet-template.md`](references/character-sheet-template.md) | **8-Panel Technical Studio Reference Sheet:** 4×2 orthographic & psychological continuity grid on neutral 18% gray backdrop, 5600K flat studio light, 85mm portrait optics, anatomical asymmetry, and signature hand/prop detail. |
| **Stage 5** | [`SKILL.md` (Stage 5)](SKILL.md#stage-5-natural-video--voiceover-dialogue-generation) | **Anti-Didactic Video & Voiceover Script:** *In medias res* openings, mid-sentence lexical self-corrections, ocular/breath cues, diagnostic *Robotic vs. Humanized* proof, and downstream image-to-video shot prompts. |

---

## 🎬 Character & Dialogue Showcases

### Showcase 1: Dr. Maren Vance (`US` Module — `Sage [70%] × Jester [30%]`)
*34 · Forensic Botanist · Willamette Valley, Oregon · Full dossier: [`examples/sample-us-character.md`](examples/sample-us-character.md)*

- **Persona Mask (Panel 5):** Composed, clinical Pacific Northwest lab specialist holding steel tweezers so her hands have a job.
- **Custom Bend & Shadow Leak (Panels 6–7):** Rigorous `Sage` empiricist bent with bone-dry `Jester` deflation—loses patience (`Panel 7` flat-lipped pause) whenever true-crime podcasts treat plant forensics like magic GPS.

<img src="assets/us-character-sheet.jpg" alt="Maren Vance — 8-Panel Technical Studio Character Reference Sheet" width="100%" />

<img src="assets/us-character-frame.jpg" alt="Maren Vance — Candid 35mm Video Still in Rainy Research Greenhouse" width="100%" />

#### Spoken Dialogue Comparison (`US` Pacific Northwest Register)

| ❌ Default AI Script (*Helpful Assistant Bleed*) | ✅ `persona` Humanized Output (*Maren Vance*) |
|---|---|
| *"Hey everyone! Have you ever wondered how tiny plants can help solve real crimes? Forensic botany isn't just about looking at leaves—it's nature's secret witness! Today we're diving into how moss samples can pinpoint a suspect's exact location. Let's unpack the science!"* | *"Every time a new investigator calls the lab, there's this... hopeful three-second pause where they think I'm gonna look at half a fern spore and give 'em a street address before lunch. `[asymmetric deadpan squint, glances toward rainy glass]` Yeah, no. I wish. Most of my week is crushed driveway moss scraped out of a boot tread—which grows on, I don't know, forty thousand culverts between Eugene and Tacoma."* |

---

### Showcase 2: Kerem Alkan (`TR` Deep Module — `Creator [75%] × Outlaw [25%]`)
*38 · Industrial Restorer & Precision Metalworker · Karaköy, Istanbul · Full dossier: [`examples/sample-tr-character.md`](examples/sample-tr-character.md)*

- **Persona Mask (Panel 5):** Measured, unbothered Karaköy workshop veteran—never smiles on cue, keeps a brass vernier caliper or part in hand (`Panel 8`).
- **Custom Bend & Shadow Leak (Panels 6–7):** Perfectionist `Creator` bent with `Outlaw` intolerance for fake "premium" marketing. Quoting brochure hype triggers a closed-mouth nasal exhale (`Panel 7`), a 2mm Turkish chin-tilt negation, and blunt *devrik* (inverted) syntax.

<img src="assets/tr-character-sheet.jpg" alt="Kerem Alkan — 8-Panel Technical Studio Character Reference Sheet" width="100%" />

<img src="assets/tr-character-frame.jpg" alt="Kerem Alkan — Candid 35mm Video Still in Karaköy Workshop" width="100%" />

#### Spoken Dialogue Comparison (`TR` Anti-Dubbing Urban Craft Register)

| ❌ Default AI Turkish (*Translationese / Assistant Slop*) | ✅ `persona` Humanized Output (*Kerem Alkan*) |
|---|---|
| *"Merhaba arkadaşlar! Bugün sizlerle birlikte son dönemde çok popüler olan bu kahve değirmenini derinlemesine inceleyeceğiz. Dış tasarımı gerçekten harika bir deneyim sunuyor, ancak günün sonunda iç mekanizmasında bazı eksikler var. Hadi gelin yakından bakalım!"* | *"Kutusuna şey yazmışlar... 'uzay sınıfı alüminyum gövde.' `[2mm chin lift, brief eyebrow flash]` Ağır da duruyor elde şimdi, hakkını yemeyeyim—ilk beş dakika falan güven veriyor insana. Sonra şu iki vidayı bir alıyorsun— `[0.5s pause, quiet nasal exhale, looks down at bench]` —yani... plastik koymuşlar demeyeyim de, bayağı bildiğin oyuncak dişlisi koymuşlar yük binen yere."* |

> **English Subtext Translation:** *"They printed—what was it—'aerospace-grade aluminum body' on the box. And look, to be fair, it feels heavy in the hand... gives you confidence for the first five minutes or so. Then you pull two screws— [nasal sigh] —I mean, I won't even call it plastic, they literally put a toy gear right on the load-bearing point."*

---

## 📦 Installation

`persona` follows the open `SKILL.md` standard and works out of the box with **Claude Code**, **Antigravity**, **Gemini CLI**, **Cursor**, **Windsurf**, and **Codex**.

### Option 1: Install via `skills` CLI (Recommended)
```bash
npx skills add canerapis/Persona-Skill
```

### Option 2: Clone Directly into Your Agent's Skills Directory

**Claude Code (Global or Project):**
```bash
# Global skill
git clone https://github.com/canerapis/Persona-Skill.git ~/.claude/skills/persona

# Or inside a specific project
git clone https://github.com/canerapis/Persona-Skill.git .claude/skills/persona
```

**Gemini CLI / Antigravity:**
```bash
git clone https://github.com/canerapis/Persona-Skill.git ~/.gemini/skills/persona
```

**Cursor / Windsurf / Workspace Skill:**
```bash
git clone https://github.com/canerapis/Persona-Skill.git .agents/skills/persona
```

---

## 🚀 Usage & Trigger Examples

Once installed, invoke `persona` naturally in any agent session:

### 1. Interactive Reverse Questionnaire Mode
```text
Use the persona skill to help me build a recurring host for our cybersecurity video series.
Ask me the Reverse Personality Questionnaire first before locking the archetype.
```

### 2. Rapid End-to-End Build with Custom Archetype Bending (`TR` Module)
```text
/persona Build a 42-year-old female emergency veterinarian in Izmir (TR module).
Primary energy looks like a calm Caregiver, EXCEPT bend her with impatient Ruler standards
whenever pet owners delay treatment after reading forum advice. Give me the full 5-stage output,
8-panel character sheet prompt, and a 35-second natural Turkish video monologue.
```

### 3. De-Robotizing an Existing Video Script (`UK` / `US` / `CN`)
```text
Run this script through the persona skill (UK module). Build a deadpan 36-year-old London
structural engineer (Sage x Outlaw bend), generate his 8-panel studio reference sheet, and
rewrite our stiff product explainer so it sounds like an actual human caught mid-thought.
```

---

## 🗂️ Repository Architecture

```text
persona/
├── SKILL.md                          # Main skill instructions (YAML frontmatter + 5-stage workflow)
├── README.md                         # English & Turkish showcase, visuals, dialogue comparisons, setup
├── LICENSE                           # MIT Open-Source License
├── .gitignore                        # Clean workspace ignore rules
├── assets/
│   ├── hero-banner.jpg               # Project editorial banner (Synthetic Mask -> Shadow Human)
│   ├── tr-character-sheet.jpg        # 8-panel studio reference sheet showcase (Kerem Alkan, TR)
│   ├── tr-character-frame.jpg        # Candid 35mm documentary video frame (Kerem Alkan, TR)
│   ├── us-character-sheet.jpg        # 8-panel studio reference sheet showcase (Maren Vance, US)
│   └── us-character-frame.jpg        # Candid 35mm documentary video frame (Maren Vance, US)
├── references/
│   ├── jungian-archetypes.md         # 12 Jungian Archetypes + Shadow + Persona conflict matrix & bending
│   ├── reverse-questionnaire.md      # 7 Reverse Personality prompts & user customization lock-in rules
│   ├── regional-modules.md           # TR (deep/priority), US, UK, CN speech & micro-gesture codes
│   └── character-sheet-template.md   # 8-panel (4x2) 18%-gray studio reference sheet prompt template
└── examples/
    ├── sample-tr-character.md        # Full Turkish character output (Questionnaire -> Sheet -> Dialogue)
    └── sample-us-character.md        # Full US/English character output (Questionnaire -> Sheet -> Dialogue)
```

---

## 🇹🇷 Türkçe Özet (Turkish Summary)

### `persona` Nedir?
Yapay zeka ile üretilen video karakterleri (Veo 3, Sora, Kling, Runway, HeyGen, ElevenLabs) görsel olarak ne kadar gerçekçi olursa olsun, konuşmaya başladıkları anda **"Yardımsever Asistan Sızıntısı" (Helpful Assistant Bleed)** ve **"Dublaj Türkçesi"** yüzünden yapaylıklarını ele verirler (*"Merhaba arkadaşlar, bugün derinlemesine inceleyeceğiz..."*, *"Günün sonunda harika bir deneyim sunuyor..."*).

**`persona`**, AI video karakterlerini didaktik, steril ve robotik anlatıcı tonundan kurtarıp psikolojik ve bedensel derinliği olan gerçek insanlara dönüştüren açık kaynaklı bir **Agent Skill** reposudur:

1. **Ters Kişilik Anketi (`reverse-questionnaire.md`):** Klasik kişilik testlerinin aksine karakteri kusurlarından, mesleki tahammülsüzlüklerinden, kamera karşısındaki savunma mekanizmalarından ve kelime ararken yaptığı 0.8 saniyelik duraksama alışkanlıklarından geriye doğru inşa eder.
2. **12 Jung Arketipi + Gölge (Shadow) + Arketip Bükme (`jungian-archetypes.md`):** Karakterin kamera açıldığında taktığı **Maske (Persona)** ile yorulduğunda veya sabrı taştığında sızan **Gölge (Shadow)** arasındaki çatışmayı kurar; kullanıcının özel isteklerine göre ana arketipi ikincil bir arketiple büker.
3. **Derin Kültürel ve Bedensel Kalibrasyon (`regional-modules.md`):** Öncelikli ve derinleştirilmiş **`TR` (Türkiye)** modülü ile birlikte `US`, `UK` ve `CN` modüllerini içerir. Türkçe dublaj kalıplarını yasaklar; devrik cümle ritmini, doğal duraksamaları (*"yani... öyle demeyeyim de"*), göz kaçırma anlarını ve mikro-jestleri (2mm çene kaldırma, burundan kısa nefes verme) metne işler.
4. **8 Panelli Teknik Stüdyo Karakter Referans Sayfası (`character-sheet-template.md`):** Çok planlı video üretiminde karakter tutarlılığını korumak için %18 nötr gri fonda, 85mm lens perspektifiyle 4×2 ızgarada (Ön, 45°, 90° Yan, Arka, Persona Maskesi, Doğal Mikro-İfade, Gölge Sızıntısı ve İmza El/Obje Detayı) stüdyo referans promptu üretir.
5. **Doğal Video ve Seslendirme Diyalogları:** Konuya ortasından giren (*in medias res*), kendi kelimesini düzelten, nefes ve bakış notlarıyla yönetilmiş gerçekçi kamera önü diyalogları yazar. Tam Türkçe örnek çıktı için: [`examples/sample-tr-character.md`](examples/sample-tr-character.md).

---

## 🤝 Contributing

Contributions—especially new deep regional soma-linguistic modules (e.g., `JP`, `DE`, `LATAM`, `FR`, `KR`) and additional archetype-bend dossiers in `examples/`—are warmly welcome. Ensure every regional module includes concrete syntax geometry, somatic micro-codes, and an explicit anti-translationese blacklist.

## 📄 License

Released under the [MIT License](LICENSE).
