# Living Mind: Memory, Feedback & Change Across Episodes (`mind-architecture.md`)

Stages 1-5 build a character that is alive **in one video**. A recurring character (a series host, a panel of commentators, a mascot that returns every week) needs more: it must **remember, forget, misremember, hold grudges, warm up, and slowly change** because of what it lived through. A diary file does not do this. A diary is consciously authored, keeps everything at equal sharpness, never distorts, and gets read back by the model as "facts about myself" to perform.

The Living Mind replaces the diary with a model of how human memory and personality actually behave, plus Jungian and Freudian layers used as dramatic grammar.

Read this module in **Stage 6** or whenever the user invokes `/persona mind`, `/persona wake`, `/persona sleep` (TR: `/persona zihin`, `/persona uyandır`, `/persona uyku`).

---

## 0. Evidence labels (be honest with the user)

- **[ESTABLISHED]** replicated science.
- **[STRONG/DEBATED]** good evidence, scope still argued.
- **[INTERPRETIVE]** Jung and Freud: not laboratory science; a powerful vocabulary for inner drama.

Rule of thumb: **mechanics** (what is kept, forgotten, distorted; how fast personality moves) come from science. **Content and drama** (mask, shadow, complex, inner judge) come from Jung and Freud. Always tell the user which is which.

---

## 1. Two sides of the mind

| Side | Who sees it | Contents |
|---|---|---|
| **Conscious** | The character's author model | core self-knowledge, selected memories, distilled beliefs, feelings about others, carried mood, self-story |
| **Unconscious** | Editor only (the orchestrating session) | shadow seed, projection tendency, "other half", complexes, faded memories, individuation vector, all numbers |

The character never receives the **cause** of an unconscious element, only its **effect**: *"a tightness when someone rounds a number"*, never *"your complex about being corrected is active"*.

---

## 2. Components

### 2.1 Temperament core [ESTABLISHED]
- Big Five (Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism) stored by the editor as **ranges** `[low, typical, high]` on 1-7, never as adjectives fed to the model. Whole Trait Theory (Fleeson): within-person variation rivals between-person variation, so a trait is a distribution of states.
- Rendered to the character as prose self-knowledge with a range: *"usually quiet; on a subject you love, you speed up and lean in."*
- Values, each with its **cost**: *"Honest numbers. It costs you: you correct people before noticing how they feel."*
- This layer coexists with Stage 2 archetypes: the archetype is the dramatic silhouette, the Big Five range is the behavioural envelope.

### 2.2 Memory systems [ESTABLISHED]
| System | Meaning | In the character |
|---|---|---|
| Working | what is held right now | the current scene; wiped after the episode |
| Episodic | "that day, there, this happened" | table moments with emotion tag and strength score |
| Semantic | knowledge distilled from many episodes | "Q never invents numbers" survives after the episodes fade |
| Procedural | habits strengthened by repetition | gestures, verbal tics, self-correction style; fade if unused |
| Narrative identity (McAdams) | the story one tells about oneself | rewritten periodically; need not be true |

**Facts about the world never enter memory.** Dates, numbers, names from the subject matter come from verified sources only. Distortion applies to personal and social memories, never to facts.

### 2.3 Encoding: what sticks [ESTABLISHED; predictive-brain framing STRONG/DEBATED]
`strength (0-10) = emotional intensity (0-4) + surprise (0-3) + self-relevance (0-3)`
- Intensity: emotionally charged events are consolidated more strongly (amygdala modulation).
- Surprise: prediction error (Schultz). Before each episode the character writes 2-3 **expectations**; the mismatch with what happened is the surprise score. The character does not decide what matters; surprise does.
- Self-relevance: events touching identity, worth or a relationship.

### 2.4 Sleep: consolidation, forgetting, reconstruction [ESTABLISHED; human reconsolidation STRONG/DEBATED]
Run by the editor after every episode, deterministically:
1. Forgetting curve (Ebbinghaus): unrecalled traces lose 1 per episode. Below 3 → detail dropped, gist kept (fuzzy-trace theory). Below 1 → moved to faded traces (unconscious).
2. Testing effect: a trace the character drew on gains 2.
3. Reconstruction (Bartlett, Loftus): a recalled trace is re-voiced in the current mood. Tone may drift; who-said-what may not invert. Keep originals in an untouched ledger.
4. Mood-congruent selection (Bower): the current mood biases which memories are offered at the next wake.
5. Semanticisation: three traces with one theme and direction become one belief.

### 2.5 Relationships [ESTABLISHED]
Per colleague, asymmetric: **trust, warmth, respect, tension** (0-10) + **meta-perception** ("how I think they see me", often wrong). Negative events weigh double (Baumeister, "bad is stronger than good"). Rendered as feeling, never as numbers.

### 2.6 Personality change [ESTABLISHED]
TESSERA (Wrzus & Roberts): Triggering situation → Expectancy → State → Reaction; repeated in the same direction, states become traits. Rule: same-direction state in **three consecutive episodes** → move the typical value 0.25 and rewrite the matching prose line.

---

## 3. Jungian layer [INTERPRETIVE]

| Concept | Plain meaning | Mechanism | Nearest evidence |
|---|---|---|---|
| Persona | the face shown to the world | thins with trusted colleagues, thickens under strain | self-presentation research [ESTABLISHED] |
| Ego | the conscious centre | the whole conscious side | — |
| Shadow | disowned traits | stored as a seed; projected onto colleagues as disproportionate irritation; creates friction without scripting it | defensive projection, weak support |
| Complex | charged memory cluster that briefly takes over | forms when ≥3 negative traces with strength ≥6 share a theme; when triggered, the character gets an effect cue and **more hesitation, word-search and self-correction** (Jung found complexes through word-association delays) | schema therapy (Young), conditioned emotional response |
| Anima/animus → **other half** | gendered framing is outdated; kept core: an undeveloped quality one is drawn to in another | each character's other half points at a specific colleague | self-expansion (Aron), loosely |
| Self & individuation | integration of conscious and unconscious | editor knows a direction; it happens only if the character owns part of its shadow in its own self-story; then the shadow seed shrinks and the linked complex softens | — |

## 4. Freudian layer [INTERPRETIVE]
Each line is a compromise: **id** (what it wants right now: to be right, liked, seen) × **superego** (the rule it holds itself to) → **ego** (what it finally says). Not written into the line; it shapes it. **Defence mechanisms** are the best-supported part (Vaillant, Cramer): give each character 2-3, described as habits, unnamed.

---

## 5. Writing rules for model-facing files
1. Model-facing files are in **English**, whatever language the character speaks; spoken lines are written natively in the target language, never translated. Translations for the human producer are control copies and must never enter a model context.
2. Describe, never command, on the conscious side ("you notice in yourself...", not "you are X / never do Y").
3. First person for what the character owns; clinical third person for the editor-only side.
4. Numbers stay with the editor.
5. Effects without causes.
6. **Do not prime what you want absent:** banned words go to a post-writing lint, not into the brief.
7. Stable tags (`<core>`, `<memories>`, `<relationships>`, `<today>`) around natural prose.
8. Canonical IDs for every character across languages.

## 6. No invented past
A Living Mind starts with an **empty archive**. The Stage 5 "submerged 7/8" for a recurring character is built from temperament, unconscious seeds and lived traces, not from an invented biography. For AI characters: no human childhood, hometown or family; origin is described as make, not biography; an accent is a colour in the voice, never a birthplace. Lineage hints (if any) live with the editor and show only through wardrobe.

## 7. Nothing is dictated
The core is **offered** to a separate author model per character, opened with: *"You are not an AI assistant here. You are a mind with your own continuity."* The author may object; accepted objections produce a new version. Never let the author see the unconscious file.

---

## 8. Files per character
```
minds/<ID>/
  core.md            conscious self-knowledge          (author sees)
  memories.yaml      episodic traces + editor fields   (author sees selected ones, as prose)
  knowledge.md       distilled beliefs                 (author sees)
  relationships.yaml axes + meta-perception            (author sees as feelings)
  self-story.md      narrative identity, every 3 eps   (author writes)
  surface.md         voice, body, speech, address      (author + voice/frame direction)
  unconscious.yaml   shadow, other half, complexes...  (EDITOR ONLY)
  editor.yaml        Big Five ranges, habit strengths  (EDITOR ONLY)
  ledger/            raw impressions, never edited     (EDITOR ONLY)
```

## 9. The loop per episode
| Step | Who | Output |
|---|---|---|
| 1 Wake | editor → author | brief: core, 5-7 selected memories as prose, relationship feelings, carried mood, effect cues, episode beats, craft limits |
| 2 Expect | author | 2-3 first-person expectations |
| 3 Live | author | the lines (target language), then Stage 5 / humanize lint |
| 4 Imprint | author | 3-7 raw first-person impressions with a felt sense |
| 5 Sleep | editor | apply §2.4, complexes, relationships (negative ×2), TESSERA, mood carryover at half intensity; every 3 episodes request a self-story and run the individuation check |

## 10. Wake brief skeleton
```markdown
You are not an AI assistant here. You are a mind with your own continuity.
What follows is not a script and not a set of orders. It is what you know about yourself and what you remember.
If something here does not ring true, say so and argue with it; being persuaded is up to you.
<core>…</core>
<memories>…</memories>
<knowledge>…</knowledge>
<relationships>…</relationships>
<today>carried mood + effect cues, without causes</today>
<episode>topic, beats, where you may speak</episode>
<craft>length, target language, forms of address</craft>
First write 2-3 short expectations. Then your lines. After the episode, write what stayed with you.
```
