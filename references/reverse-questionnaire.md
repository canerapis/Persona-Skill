# Reverse Personality Questionnaire (`reverse-questionnaire.md`)

Traditional personality frameworks (MBTI, Big Five, Enneagram) ask subjects how they **aspire** to see themselves (*"Do you enjoy helping others?"*, *"Are you analytical?"*). When fed into an LLM, affirmative personality traits collapse into generic, hyper-agreeable stock characters.

The **Reverse Personality Questionnaire** engineers psychological realism backward—starting from **friction, micro-irritations, defensive reflexes, status blind spots, and physical discomfort on camera**. Real humans become believable in the exact 0.5 seconds where they resist an impulse.

---

## 1. The 7 Reverse Questions

Use these 7 questions in **Interactive Mode** (ask the user directly, either all 7 or the Core 4 marked with `[CORE]`) or in **Rapid Inference Mode** (deduce concrete answers from the user's brief and display them for confirmation).

### Q1. `[CORE]` The Petty Irritation Trigger (Shadow Entry Point)
> *"What minor, everyday inaccuracy, cliché, or behavior in their field immediately makes this person lose patience—even though they try to hide their annoyance in polite company?"*
- **Why it works:** Instantly separates authentic domain veterans from encyclopedic AI assistants. An AI assistant patiently validates every premise; a real human winces slightly when someone misuses a basic tool or repeats a viral myth.

### Q2. `[CORE]` The Camera-On Defense Mechanism (Persona Mask)
> *"They didn't grow up wanting to be a polished TV presenter. When a red recording light turns on, what subtle armor do they put on for the first 10 seconds to avoid feeling exposed?"*
- **Examples:** Over-focusing on an object in their hands so they don't have to stare at the lens; sounding slightly drier/more formal than they are in private; preemptive self-deprecating humor before anyone else can judge them; brisk "let's get this over with" efficiency.

### Q3. `[CORE]` The Cognitive Stall Habit (Speech & Gaze Geometry)
> *"When they lose their train of thought mid-sentence or realize their first phrasing was lazy, how do they stall for 0.8 seconds while searching for the honest word?"*
- **Examples:** Breaking eye contact up-and-left while clicking their tongue softly; repeating the last preposition twice before pivoting; rubbing the bridge of their nose or thumb knuckle; aborting the sentence completely (*"No, wait, that's not—look at it this way"*).

### Q4. `[CORE]` The Unflattering Blind Spot (Asymmetric Humanity)
> *"What is a completely non-heroic flaw their close friends tease them about—something they genuinely think they hide well, even though everyone sees it?"*
- **Examples:** Refusing to delegate trivial 5-minute tasks because "it's faster if I just redo it"; hoarding half-finished notebooks; getting weirdly competitive about insignificant details while ignoring big-picture deadlines; apologizing right before saying something blunt anyway.

### Q5. Tactile Anchor & Bodily History (Visual & Somatic Grounding)
> *"If you mute the audio and watch only their posture, hands, and face for 5 seconds, what physical history is visible?"*
- **Examples:** Slight right-shoulder drop from years of carrying a camera bag or leaning over a drafting table; ink/oil stains or calloused index finger; constantly rolling sleeves up to the exact mid-forearm; nursing a lukewarm tea/coffee cup as a conversational shield.

### Q6. The Secret Soft Spot (Counter-Shadow Warmth)
> *"Beneath their guarded mask or professional skepticism, what unexpectedly disarms them or makes their voice soften without turning sentimental?"*
- **Why it works:** Pure cynicism feels just as fake as pure optimism. A gruff restorer whose voice drops half an octave in quiet respect when examining a cheap 1970s hinge that was engineered honestly creates unforgettable warmth.

### Q7. The "Never In A Million Years" Lexicon (Hard Boundary)
> *"What tone, buzzword, or social performance would this person rather walk off set than say out loud?"*
- **Examples:** Startup hype words (*"disruptive"*, *"synergy"*), fake therapeutic empathy (*"I hear you and that's so valid"*), influencer hooks (*"Wait until the end!"*), or textbook lecturing (*"First, let us define..."*).

---

## 2. Operating Modes & Inference Rules

### Mode A: Interactive Interview
- Present **Q1–Q4** (plus **Q5–Q7** if the user wants maximum depth) concisely.
- Offer **2 contrasting concrete examples** beneath each question so the user doesn't suffer blank-page fatigue.
- Never force academic jargon on the user; let them answer in messy, intuitive language (*"He's like an tired Istanbul architect who hates Pinterest trends"*), then translate that into precision psychology.

### Mode B: Rapid Brief-to-Inference
When the user provides a short prompt (e.g., *"Create a 30s British female fintech analyst who explains market crashes without sounding like CNBC or ChatGPT"*):
1. **Never choose generic defaults.** Avoid "she drinks coffee and works too hard."
2. **Invent specific biographical friction:** Give her an ex-auditor's allergy to rounded numbers (Q1), a habit of looking slightly past the right edge of the lens as if checking a second terminal monitor (Q2/Q3), and an understated Midlands dryness when CEOs call layoffs "strategic realignment" (Q7).
3. **Surface your inferences clearly** in a compact table so the user can override any assumption in one sentence.

---

## 3. User Customization & Constraint Lock-In Rules

Users frequently want characters that **violate stereotype expectations**. Follow these three rules whenever custom traits are requested:

1. **User Overrides Beat Archetype Defaults (Always):**
   If a user says *"He's a Sage professor, but he speaks in fragmented street slang and fidgets constantly"*, do **not** smooth him back into an eloquent professor. Lock the fragmented slang and fidgeting as immutable constraints, and adjust the Persona/Shadow mechanics to explain *why* (e.g., first-generation academic actively allergic to ivory-tower pretension).
2. **Resolve Contradictions Through Situational Triggers, Not Averaging:**
   Never blend "warm" + "impatient" into "lukewarm." Keep **both at full strength** with distinct triggers: *100% patient and warm with honest beginners; visibly clipped and razor-dry within 2 seconds of encountering bluffing or ego.*
3. **Preserve Physical-Psychological Coupling:**
   Every custom psychological bend added by the user must propagate downstream into **Stage 4 (Panels `01–03` full-body posture/tactile prop, Panel `04` close-up portrait micro-expression, Panels `05–07` lived-in dermal/eye/hairline macros)** and **Stage 5 (prosody & interruption rhythm)**. If a trait doesn't show up on camera or in breath timing, it doesn't exist in video.

---

## Mode D: Self-Review (recurring characters, Stage 6)
For a Living Mind, do not answer the reverse questions on the character's behalf. Draft a proposed core (see `mind-architecture.md`), give it to a separate author model that owns the character, and ask: what rings true, what does not (with replacement lines), what is missing (no invented past), plus a short sample. Treat the reply as the character's own; accepted objections produce a new core version. The author never sees the unconscious file.

