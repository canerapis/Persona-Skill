# 8-Panel Technical Studio Character Reference Sheet (`character-sheet-template.md`)

Multi-shot AI video workflows (Veo 3, Runway Gen-4, Kling, Sora, Wan) suffer from **Identity & Micro-Expression Drift** when anchored only to a single dramatic portrait. Dramatic lighting bakes fake shadows into cheekbones, wide-angle lenses warp nasal proportions, and smiling stock portraits give the video model no ground truth for **side profiles, back-of-head continuity, irritation, or hand details**.

`persona` solves this in **Stage 4** by generating a strict **8-Panel (4 columns × 2 rows) Technical Studio Casting & Continuity Reference Sheet**.

---

## 1. The 8-Panel (4×2 Grid) Architecture

```text
+-----------------------+-----------------------+-----------------------+-----------------------+
| P1: FRONT ORTHO       | P2: 45° THREE-QUARTER | P3: 90° SIDE PROFILE  | P4: REAR BACK VIEW    |
| Medium chest-up shot  | Medium chest-up shot  | Strict 90° silhouette | Hairline, neck,       |
| Baseline shoulder     | Cheekbone, brow ridge | Nose bridge, chin,    | ear shape & collar    |
| posture & collar      | & jaw volume          | forward-neck habit    | continuity            |
+-----------------------+-----------------------+-----------------------+-----------------------+
| P5: PERSONA MASK      | P6: AUTHENTIC BEND    | P7: SHADOW LEAK       | P8: SOMATIC HANDS     |
| Tight face close-up   | Tight face close-up   | Tight face close-up   | Tight close-up of     |
| Composed "camera-on"  | Asymmetric wry smile, | Guarded fatigue,      | hands + signature     |
| neutral baseline      | dry squint, warmth    | irritation, mid-sigh  | tactile prop/habit    |
+-----------------------+-----------------------+-----------------------+-----------------------+
```

---

## 2. Optical & Studio Discipline (Why Every Token Matters)

Always enforce these 5 physical parameters in the generated prompt:

1. **`18% Neutral Middle-Gray Seamless Studio Backdrop`:** Prevents color-cast spill onto skin tones and hair edges, allowing clean subject extraction and arbitrary relighting in downstream image-to-video shots.
2. **`Soft Even 5600K Studio Key & Fill Lighting`:** Illuminates both sides of the face cleanly without crushing shadow detail or washing out pore texture. Never put cyberpunk neon, sunset rim light, or harsh chiaroscuro inside the reference sheet itself!
3. **`85mm Prime Portrait Lens Perspective`:** Eliminates 24mm/35mm selfie distortion, preserving true craniofacial ratios across P1, P2, and P3.
4. **`Anatomical Asymmetry & Unretouched Skin Micro-Texture`:** Explicitly call for visible skin pores, fine asymmetric expression lines, natural under-eye vascularity/hollows, slightly uneven eyebrow arch or lip line, and stray flyaway hair strands. This breaks the "airbrushed AI mannequin" prior.
5. **`Matte Lived-In Natural Fabrics`:** Washed cotton twill, softened linen, heather jersey, weathered canvas, brushed wool—with subtle collar wear and micro-creases. Avoid glossy synthetic leather or high-frequency moiré patterns that shimmer in video models.

---

## 3. Master Prompt Template (Copy-Paste Engine)

Fill all `{BRACKETED_VARIABLES}` using Stages 1–3 before presenting to the user:

```text
Photorealistic 8-panel technical studio character reference sheet arranged in a clean 4 columns by 2 rows grid on a neutral 18% middle-gray seamless studio backdrop, thin clean technical grid borders, soft even 5600K diffused studio photography lighting, shot on 85mm prime portrait lens, natural unretouched human skin texture with visible pores, fine lines, and subtle anatomical asymmetry, zero airbrushing.

SUBJECT: {AGE}-year-old {CULTURAL_HERITAGE_AND_GENDER}, {OCCUPATION_AND_MILIEU}. {CRANIOFACIAL_STRUCTURE_AND_ASYMMETRY_ANCHORS}. {SKIN_TONE_AND_LIVED_IN_TEXTURE_DETAILS}. {HAIR_AND_FACIAL_HAIR_WITH_IMPERFECTIONS}. {EYE_COLOR_AND_PERIOCULAR_FATIGUE_OR_LINES}. Wearing {MATTE_LAYERED_WARDROBE_WITH_WEAR_DETAILS}.

TOP ROW (Orthographic Turnaround — Medium Chest-Up Framing):
- Panel 1 (Top-Left): Front orthographic medium shot facing camera, natural relaxed posture showing {SUBTLE_POSTURE_HABIT}.
- Panel 2 (Top-Center-Left): 45-degree three-quarter medium shot showing cheekbone volume, jawline, and brow depth.
- Panel 3 (Top-Center-Right): Strict 90-degree side profile medium shot showing exact nose bridge contour, ear shape, jawline, and {NECK_POSTURE_DETAIL}.
- Panel 4 (Top-Right): Rear back view medium shot showing back of head, natural hairline, stray hairs, and jacket/shirt collar structure.

BOTTOM ROW (Psychological Micro-Expressions & Somatic Detail — Tight Macro Framing):
- Panel 5 (Bottom-Left — Persona Mask): Tight close-up of face looking into lens with {PERSONA_MASK_EXPRESSION_DESCRIPTION}.
- Panel 6 (Bottom-Center-Left — Authentic Micro-Expression): Tight close-up showing {SECONDARY_BEND_ASYMMETRIC_EXPRESSION_DESCRIPTION}.
- Panel 7 (Bottom-Center-Right — Shadow Leak): Tight close-up showing {SHADOW_LEAK_EXPRESSION_MID_EXHALE_OR_IRRITATION}.
- Panel 8 (Bottom-Right — Somatic Hands & Prop): Tight close-up of {HAND_TEXTURE_AND_CALLOUSES} interacting with {SIGNATURE_TACTILE_PROP_OR_NERVOUS_HABIT} against torso/wardrobe.

Authentic cinema casting continuity photography, Kodachrome/Portra neutral color science, razor-sharp focus across all 8 panels, exact identity consistency across every panel.
```

### Recommended Negative Prompt Block (For Flux / SDXL / Midjourney `--no` / Imagen)
```text
plastic skin, airbrushed, beauty filter, symmetrical mannequin face, 3D render, CGI, Unreal Engine, waxed skin, dramatic neon rim lighting, harsh colored shadows, wide-angle lens distortion, exaggerated cartoon expressions, stock photo open-mouth fake laugh, glossy synthetic fabric
```

---

## 4. Model-Specific Adapters

- **Nano Banana / Imagen / Gemini Image Generation:** Use `--aspect 16:9` (ideal for a 4×2 landscape grid). Include the full natural-language Master Prompt above verbatim; specify *"clean thin white technical grid borders"* or *"numbered panels 1 to 8"*.
- **Midjourney v6.1 / v7:** Append `--ar 16:9 --style raw --stylize 80 --no airbrushed, 3d render, neon lighting, cartoon`. Keep panel descriptions crisp and comma-separated.
- **Flux.1 Pro / Dev:** Flux excels at natural-language spatial layouts—explicitly keep `"arranged in a 4 columns by 2 rows grid"` in the first 18 tokens.
- **Downstream Video Pipelines (Veo 3 / Kling / Runway Gen-4):**
  - Crop **Panel 1 + Panel 2 + Panel 6** (or pass the full 8-panel sheet as `character_reference` / `subject_reference`) alongside the Stage 5 scene shot prompt so the video generator inherits both bone structure and the character's asymmetric micro-expression range.
