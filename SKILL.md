---
name: persona
description: Build psychologically grounded, non-robotic AI video characters from scratch. Strips away didactic "helpful AI assistant" tone by running a Reverse Personality Questionnaire, mapping characters onto 12 Jungian Archetypes + Shadow + Persona/Mask friction, bending archetypes to custom user constraints, calibrating regional speech/gesture codes (deep TR, US, UK, CN), and generating an 8-panel technical studio character reference sheet prompt plus natural, hesitant, lived-in video and voiceover dialogues.
---

# Persona — Humanizing AI Video Characters

AI-generated video characters (Veo, Sora, Kling, Runway, Wan, HeyGen, ElevenLabs + lip-sync) fail not because of pixel resolution, but because of **Helpful Assistant Bleed**: symmetrical sentences, relentless eye contact, broadcast-anchor enthusiasm, plastic facial symmetry, and zero internal friction.

`persona` replaces stock adjective prompting (*"friendly, smart 35-year-old expert"*) with **structural psychological friction**—specifically the collision between a character's **Persona (Social Mask)**, their **Core Jungian Drive**, and their **Shadow (Repressed Leak)**—and locks visual continuity across multi-shot video generation using an **8-Panel Technical Studio Character Reference Sheet**.

---

## When to Trigger This Skill

Activate `persona` whenever the user wants to:
- Create a realistic recurring AI video character, host, spokesperson, documentary subject, UGC creator, or fictional persona.
- Fix robotic, didactic, "ChatGPT-sounding", or dubbing-translated video/voiceover scripts.
- Generate a multi-angle character reference sheet / turnaround prompt for consistent AI video generation.
- Build culturally authentic characters with regional micro-expressions, filler habits, and somatic tells (especially **Turkish `TR`**, **American `US`**, **British `UK`**, or **Mandarin `CN`**).

---

## Progressive Reference Loading

Load reference modules on demand as you progress through the 5 stages:

1. [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md) — **Read in Stage 1.** Contains the 7 Reverse Personality prompts, Rapid Inference rules, and User Customization / Lock-in rules.
2. [`references/jungian-archetypes.md`](references/jungian-archetypes.md) — **Read in Stage 2.** Contains the 12 Jungian Archetypes + Shadow + Persona/Mask conflict matrix and the **Archetype Bending Protocol**.
3. [`references/regional-modules.md`](references/regional-modules.md) — **Read in Stage 3.** Contains deep **TR** (priority), **US**, **UK**, and **CN** linguistic rhythms, discourse particles, somatic micro-gestures, and anti-AI-slop blacklists.
4. [`references/character-sheet-template.md`](references/character-sheet-template.md) — **Read in Stage 4.** Contains the strict 8-panel (4×2) 18%-gray studio reference sheet prompt architecture and model-specific adapters.
5. [`examples/sample-tr-character.md`](examples/sample-tr-character.md) & [`examples/sample-us-character.md`](examples/sample-us-character.md) — Consult as gold-standard output benchmarks when calibrating depth and formatting.

---

## The 5-Stage Humanization Workflow

Execute the workflow sequentially. Do **not** skip psychological friction mapping to jump straight to dialogue or image prompts—visual and vocal realism depend directly on the Persona/Shadow tension established in Stages 1–3.

### Stage 1: Reverse Personality Questionnaire (Friction Discovery)

Standard personality tests (MBTI, Big Five, Enneagram) categorize how people *idealize* themselves, producing flat archetypes. `persona` builds characters backward from **involuntary friction, defensive reflexes, and petty cognitive habits**.

Read [`references/reverse-questionnaire.md`](references/reverse-questionnaire.md) and choose the execution mode that matches the user's input:

- **Mode A — Interactive Discovery (Default when brief is open-ended):** Present the **7 Reverse Questions** (or a tight 4-question subset if the user wants speed). Wait for the user's answers before moving to Stage 2.
- **Mode B — Rapid Brief-to-Inference (When user says *"just build it"* or gives a rich brief):** Answer all 7 Reverse Questions autonomously on the user's behalf by deducing specific, non-cliché flaws from their brief. Explicitly display the inferred answers so the user can audit or tweak them.
- **Mode C — Constraint-First Override:** Whenever the user specifies explicit overrides (e.g., *"Make her a warm Caregiver doctor, EXCEPT she visibly hates small talk and gets impatient when people self-diagnose from TikTok"*), treat user constraints as **immutable locks** and deduce the remaining answers around that contradiction.

---

### Stage 2: Jungian Triadic Matrix & Archetype Bending

Read [`references/jungian-archetypes.md`](references/jungian-archetypes.md). Map the Stage 1 friction profile into a three-layer psychological engine:

1. **Primary Jungian Archetype (1 of 12):** The core existential motor (*Innocent, Everyman, Hero, Caregiver, Explorer, Outlaw/Rebel, Lover, Creator, Jester, Sage, Magician, Ruler*).
2. **The Persona (Camera Mask):** How the character *tries* to appear during the first 5 seconds of recording (e.g., *"Measured, unbothered workshop veteran"*).
3. **The Shadow (Involuntary Leak):** The repressed trait that leaks through micro-expressions and syntax whenever the character is tired, challenged, or searching for words (e.g., *"Perfectionist resentment—quietly convinced nobody else notices 0.5mm tolerances"*).
4. **Custom Archetype Bend (The Humanizer Twist):** Pure archetypes feel mythic rather than lived-in. Apply a **15%–35% Secondary Bend** from a contrasting archetype or user request (e.g., `Creator` [75%] bent with `Cynical Outlaw` [25%], or `Sage` [70%] bent with `Self-Deprecating Jester` [30%]). Document the exact **Leak Trigger**—the specific moment on camera when the Mask slips and the Shadow/Bend shows.

---

### Stage 3: Regional & Cultural Soma-Linguistic Calibration

Read [`references/regional-modules.md`](references/regional-modules.md) and select the target cultural module (`TR` [deep/priority], `US`, `UK`, `CN`, or hybrid diaspora).

Lock down four concrete behavioral registers before generating visuals or scripts:
1. **Cadence & Syntax Geometry:** Elliptic vs. linear phrasing, mid-sentence restarts, pronoun dropping, trailing clauses.
2. **Authentic Discourse Particles (Non-Robotic Fillers):** Natural cognitive-search markers (e.g., Turkish *"yani... şey değil de"*, British *"right, well—broadly"*, US *"I mean—look"*, Mandarin *"其实吧... 怎么说呢"*), strictly rationed so they sound spontaneous rather than caricatured.
3. **Somatic & Ocular Micro-Codes:** Where their eyes go when retrieving a memory (people break lens contact to think!), how they express disagreement (e.g., TR 2mm chin tilt + quiet nasal exhale; UK tight-lipped micro-nod), and what their hands fidget with.
4. **Anti-AI-Slop Blacklist:** Explicitly ban LLM clichés and translationese calques for that language (e.g., banning *"Harika bir soru!"*, *"Günün sonunda"*, *"Hadi derinlemesine inceleyelim"* in `TR`; banning *"Today we're diving into"*, *"Let's unpack that"*, *"Game-changer"* in `US`/`UK`).

---

### Stage 4: 8-Panel Technical Studio Character Reference Sheet

Read [`references/character-sheet-template.md`](references/character-sheet-template.md). Translate the psychological and cultural profile into **anatomical lived-in specificity** and output a master **8-Panel (4 columns × 2 rows) Technical Studio Reference Sheet Prompt**.

Enforce these non-negotiable technical rules:
- **Zero Plastic Symmetry:** Include at least **3 lived-in anatomical anchors** (e.g., slight nasal bridge asymmetry, uneven brow arch when skeptical, natural under-eye hollows, visible pores, childhood scar, or 3-day uneven salt-and-pepper stubble) and **2 wardrobe wear anchors** (washed cotton collar roll, softened canvas seams, matte natural fabrics—never shiny CGI textures).
- **Lighting & Lens Discipline:** `18% neutral middle-gray seamless studio backdrop`, `even 5600K diffused studio key/fill lighting` (no dramatic neon rim lights that corrupt downstream video relighting), `85mm portrait lens perspective` (eliminates wide-angle nose distortion).
- **Exact 8-Panel Layout (4×2 Grid):**
  - **P1:** Medium Front Orthographic (baseline posture & subtle shoulder asymmetry)
  - **P2:** Medium 45° Three-Quarter View (cheekbone/jaw volume)
  - **P3:** Medium 90° Strict Side Profile (neck posture, nose/chin silhouette)
  - **P4:** Medium Rear Back View (hairline, collar, back-of-head continuity)
  - **P5:** Tight Close-Up — **Persona Mask** (composed "camera-on" baseline)
  - **P6:** Tight Close-Up — **Authentic Micro-Expression** (asymmetric wry half-smile, dry squint, or quiet curiosity)
  - **P7:** Tight Close-Up — **Shadow Leak** (guarded irritation, cognitive fatigue, mid-exhale disbelief)
  - **P8:** Tight Close-Up — **Signature Somatic Tell / Hands & Tactile Prop** (calloused fingers, pen/caliper/tweezers/tea-glass habit)

---

### Stage 5: Natural Video & Voiceover Dialogue Generation

Generate the final spoken script and multi-modal video direction. Never output a clean essay disguised as speech.

#### Core Anti-Didactic Dialogue Rules
1. **Enter *In Medias Res*:** Cut the throat-clearing intro. Start mid-observation, mid-action, or mid-correction—as if the camera started rolling 3 seconds late.
2. **Cognitive Search & Self-Correction:** Include at least one moment per 30 seconds where the speaker reaches for an obvious word, rejects it mid-breath, glances away from the lens, and picks a more concrete, idiosyncratic phrasing.
3. **Subtext & Somatic Contradiction:** Pair understated words with contrasting physical micro-cues (`[glances down at thumb, short nasal exhale before looking back at lens]`).
4. **Asymmetric Rhythm:** Alternate between rapid, clipped bursts (when speaking from muscle memory) and abrupt trailing pauses (when hitting emotional friction or skepticism).
5. **End Without a CTA Bow:** Unless the user explicitly requires an ad call-to-action, never close with *"Don't forget to like and subscribe!"* or *"To summarize..."*. End on an offhand observation, a dry shrug, or returning attention to the physical task in front of them.

#### Required Stage 5 Deliverables
Always format Stage 5 with:
1. **Diagnostic Contrast Box (Before vs. After):** A 2–3 line comparison showing how a default robotic AI assistant would say the core point vs. how *this specific character* says it.
2. **Time-Coded Camera & Voiceover Script:** Spoken dialogue paired inline with `[Ocular / Somatic Micro-Cue]` and `(Vocal Prosody / Breath Note)`.
3. **Video Generation Shot Prompt(s):** Ready-to-paste shot prompt(s) referencing the 8-panel character sheet for image-to-video engines (Veo 3, Kling, Runway, Sora, Wan).

---

## Final Output Structure Checklist

When delivering a completed `persona` character dossier, structure the markdown cleanly:
1. **Character Header Card** (Name, Age, Milieu, Region Module, Core Contradiction in 1 sentence)
2. **Stage 1 — Reverse Questionnaire Profile** (User answers or audited inferences + custom locks)
3. **Stage 2 — Jungian Triadic Matrix & Custom Bend** (Primary Archetype, Persona Mask, Shadow Leak, Secondary Bend %, Leak Trigger)
4. **Stage 3 — Regional Soma-Linguistic Register** (Syntax habits, rationed fillers, ocular/hand tells, banned AI phrases)
5. **Stage 4 — 8-Panel Technical Studio Character Sheet Prompt** (Copy-paste master prompt + negative prompt block)
6. **Stage 5 — Natural Video & Voiceover Dialogue** (Robotic vs. Humanized contrast + performed script + I2V shot prompt)
