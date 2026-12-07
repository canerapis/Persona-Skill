# 8-Panel Technical Studio Character Reference Sheet (`character-sheet-template.md`)

Multi-shot AI video workflows (Veo 3, Sora, Kling, Runway Gen-4, Wan) suffer from **Craniofacial, Proportion, and Dermal Drift** when anchored only to a single portrait. Dramatic colored lighting bakes false shadows into bone structure, missing side/back views force video models to hallucinate posture and shoe silhouettes, and portrait-only references lose raw pore texture, iris color fibers, hairline geometry, and fabric weave colors.

`persona` solves this in **Stage 4** by generating a strict **8-Panel Technical Drafting & Studio Continuity Reference Sheet** (`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`).

---

## 1. Exact 8-Panel Technical Sheet Blueprint (16:9 Landscape)

```text
+---------------------------------------------------------------------------------------------------+
| +                         REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}                             + |
+------+--------------------+--------------------+--------------------+-----------------------------+
|      | 01. FULL-BODY      | 02. FULL-BODY      | 03. FULL-BODY      | 04. FRONTAL CLOSE-UP        |
|200cm | FRONT VIEW         | RIGHT SIDE PROFILE | BACK VIEW          | PORTRAIT                    |
| 190  |                    | VIEW               |                    |                             |
|176cm |   [Head-to-toe     |   [Head-to-toe     |   [Head-to-toe     |   [Double-wide hero         |
| 160  |    orthographic    |    strict 90°      |    orthographic    |    shoulders-up 85mm        |
| 140  |    standing front  |    right profile   |    rear standing   |    close portrait showing   |
| 120  |    aligned to cm   |    showing spinal  |    showing back    |    authentic asymmetric     |
| 100  |    height scale,   |    posture, nose/  |    haircut, coat   |    Persona/Bend micro-      |
|  80  |    natural stance  |    chin contour,   |    tailoring,      |    expression, eyewear/     |
|  60  |    & optional      |    garment drape   |    trousers &      |    accessories & real       |
|  40  |    tactile prop]   |    & footwear]     |    heel stance]    |    unretouched skin]        |
|  20  |                    |                    |                    |                             |
| 0 cm |                    |                    |                    |                             |
+------+----+---------------+--------+-----------+------------+-------+-----------------------------+
| 05. SKIN TEXTURE                   | 06. EYE COLOR          | 07. HAIRCUT &        | 08. COLOR    |
| [Extreme macro crop of cheek /     | [Extreme macro of one  | HAIRLINE             | PALETTE      |
|  nasolabial fold / temple: raw     |  eye + brow (+ frame   | [Tight macro of      | [4 textured  |
|  pores, fine lines, moles/freckles,|  rim): iris fibers,    |  crown, hairline,    |  material    |
|  dimple crease, stubble follicles] |  catchlight & lashes]  |  roots & curl/wave]  |  swatches]   |
+------------------------------------+------------------------+----------------------+--------------+
```

---

## 2. Panel-by-Panel Engineering Rules

1. **Drafting Frame & Header Bar:**
   - Light technical gray (`#D8D8D8`) outer drafting frame with crisp `1px` black technical borders, corner/edge `+` registration crosshairs, and uppercase header strips above each panel.
   - Top banner title: **`REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}`** (e.g., `SUBJECT NN-34`, `SUBJECT KK-31`, `SUBJECT HF-68`, `SUBJECT OO-57`).
2. **Left Metric Height Scale (`0 cm` – `200 cm`):**
   - Vertical centimeter ruler along the left margin of Panel `01`, ticked every `10 cm` (`0 cm`, `10`, `20` ... `190`, `200 cm`), highlighting the character's exact stature in bold (e.g., **`176 cm`**, **`174 cm`**, **`193 cm`**, **`160 cm`**) aligned precisely with the crown of their head.
3. **Upper Row (~68% Canvas Height — Seamless Neutral `#BDBDBD` Studio Gray, 5600K Flat Light):**
   - **`01. FULL-BODY FRONT VIEW`** (~19% width): Head-to-toe standing front view. Captures shoulder tilt, natural hand resting habit (or small signature tactile prop such as a Rubik's cube, rings, or breast-pocket fountain pen), full trousers drape, and shoes.
   - **`02. FULL-BODY RIGHT SIDE PROFILE VIEW`** (~19% width): Head-to-toe strict 90° right-side profile view. Locks nose/chin projection, forward-neck or upright spinal posture, jacket/cardigan side drape, and shoe sole profile.
   - **`03. FULL-BODY BACK VIEW`** (~19% width): Head-to-toe rear view. Locks nape hairline, back garment seams/patterns, and stance width.
   - **`04. FRONTAL CLOSE-UP PORTRAIT`** (~38% width, double-wide top-right): Shoulders-up 85mm close portrait. **Crucial Psychological Rule:** Never render a dead passport mugshot. Infuse the character's Stage 2 **Persona Mask × Secondary Bend micro-expression** (e.g., wry asymmetric dimpled grin, peering gently over lowered wire spectacles, knowing one-brow lift, perceptive head tilt).
4. **Lower Row (~24% Canvas Height — 4 Equal 100mm Macro & Swatch Panels):**
   - **`05. SKIN TEXTURE`**: Extreme macro dermal crop (cheek, temple, or nasolabial fold). Must show raw unretouched pores, fine micro-wrinkles, freckles/age spots, dimple creases, vellus hair or stubble follicles, and eyeglass-arm skin contact if applicable.
   - **`06. EYE COLOR`**: Extreme macro single-eye crop including eyebrow (and eyeglass rim edge if worn). Shows exact iris pigmentation, radial fibers, softbox catchlight, individual lashes, and periocular crow's feet.
   - **`07. HAIRCUT & HAIRLINE`**: Tight macro crop from forehead/brows upward showing hairline geometry, root regrowth or silvering, and curl/wave clump texture (may show split front/back hairline for structured long/swept hair).
   - **`08. COLOR PALETTE`**: Clean light-gray technical card displaying **4 square material-textured swatches** (fabric weave, knit, metallic finish, acetate, or skin tone) with crisp 1–2 word title-case labels underneath each square (e.g., `Petrol Blue | White | Gold | Olive Skin`).

---

## 3. Master Prompt Template (Copy-Paste Engine)

Populate all `{BRACKETED_VARIABLES}` from Stages 1–3 before outputting to the user:

```text
Photorealistic 16:9 technical character continuity sheet framed in a clean light-gray (#D8D8D8) architectural drafting border with thin black 1px grid lines, corner "+" registration crosshairs, and bold uppercase top title banner reading "REFERENCE SHEET: SUBJECT {INITIALS}-{AGE}". Left margin beside Panel 01 features a crisp vertical metric height scale from "0 cm" at floor level up to "200 cm", highlighting "{HEIGHT_CM} cm" in bold aligned with the top of the subject's head. Shot on 85mm portrait and 100mm macro cinema lenses against a seamless neutral middle-gray (#BDBDBD) studio backdrop under soft, flat, even 5600K diffused studio lighting, zero dramatic colored shadows, zero airbrushing.

SUBJECT ({INITIALS}-{AGE}): {AGE}-year-old {HERITAGE_AND_GENDER}, {HEIGHT_CM} cm tall, {BODY_BUILD_AND_POSTURE}. {CRANIOFACIAL_FEATURES_AND_ASYMMETRY}. {SKIN_TONE_AND_LIVED_IN_DERMAL_DETAILS}. {EYES_EYEBROWS_AND_EYEWEAR}. {HAIR_COLOR_CUT_AND_TEXTURE}. Wearing {COMPLETE_HEAD_TO_TOE_MATTE_WARDROBE_FOOTWEAR_AND_SIGNATURE_ACCESSORIES_OR_PROP}.

UPPER ROW (4 Panels Across):
- "01. FULL-BODY FRONT VIEW": Tall vertical head-to-toe orthographic front standing shot aligned to the {HEIGHT_CM} cm mark on the left height ruler, showing full outfit, footwear, natural posture, and {SMALL_TACTILE_PROP_OR_HAND_DETAIL}.
- "02. FULL-BODY RIGHT SIDE PROFILE VIEW": Tall vertical head-to-toe strict 90-degree right-side profile standing shot showing exact nose/chin silhouette, spinal posture, garment side drape, and shoe profile.
- "03. FULL-BODY BACK VIEW": Tall vertical head-to-toe rear orthographic standing shot showing back of haircut, shoulder line, back garment tailoring, trousers, and shoe heels.
- "04. FRONTAL CLOSE-UP PORTRAIT": Double-wide top-right shoulders-up 85mm close portrait capturing {PSYCHOLOGICAL_MICRO_EXPRESSION_FROM_STAGE_2}, authentic skin pores, and lived-in human presence.

LOWER ROW (4 Equal Macro & Material Panels Across):
- "05. SKIN TEXTURE": Extreme 100mm macro crop of {CHEEK_OR_TEMPLE_REGION} showing raw unretouched pores, {FRECKLES_MOLES_WRINKLES_DIMPLES_OR_STUBBLE_FOLLICLES}, natural skin micro-grain.
- "06. EYE COLOR": Extreme 100mm macro crop of one {EYE_COLOR_DETAIL} eye, radial iris fibers, studio catchlight, eyelashes, {EYEBROW_AND_OPTIONAL_GLASSES_RIM_DETAIL}, and fine periocular lines.
- "07. HAIRCUT & HAIRLINE": Tight macro crop from eyebrows upward showing exact forehead hairline, {HAIR_TEXTURE_CURLS_ROOTS_OR_SILVER_THREADS}.
- "08. COLOR PALETTE": Clean technical card with 4 square textured material swatches side by side labeled underneath: "{SWATCH_1_NAME}", "{SWATCH_2_NAME}", "{SWATCH_3_NAME}", "{SWATCH_4_NAME}".

Ultra-sharp cinema casting continuity photography, neutral color science, exact anatomical, wardrobe, and lighting consistency across all 8 panels.
```

### Recommended Negative Prompt Block
```text
airbrushed skin, beauty filter, plastic mannequin face, CGI, 3D render, dramatic neon rim light, harsh colored shadows, wide-angle selfie distortion, cropped feet in full-body panels, mismatched clothing between panels, garbled labels, stock-photo fake open-mouth laugh
```

---

## 4. Downstream Video Pipeline Usage (Veo 3, Kling, Runway, Sora, Wan)

- **Full-Scene / Walking / Wide Shots:** Crop or pass **`01. FULL-BODY FRONT VIEW` + `02. FULL-BODY RIGHT SIDE PROFILE VIEW`** together with **`08. COLOR PALETTE`** so wardrobe drape, stature (`{HEIGHT_CM} cm`), and footwear stay locked across cuts.
- **Talking-Head / Medium Close-Up Dialogue Shots:** Anchor on **`04. FRONTAL CLOSE-UP PORTRAIT` + `05. SKIN TEXTURE` + `06. EYE COLOR`** so close-up video generation preserves raw skin pores, eyewear reflections, and asymmetric facial muscle habits without reverting to glossy AI avatar skin.
