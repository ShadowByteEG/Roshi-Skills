# Color Workflow

Color is a three-stage process, in this order: **correction first, then look, then LUT**. Never apply a look or a LUT to uncorrected footage — it bakes the problems in.

## Stage 1 — Correction (fix what is wrong)
Do this per shot, before any stylistic grading:
- **Exposure:** no crushed blacks (detail lost in shadows) and no clipped highlights (detail lost in bright areas). Check the waveform/scopes, not just the screen.
- **White balance:** whites must be neutral. Fix mixed lighting first (for example a warm lamp plus cool daylight in one shot) — if it cannot be fixed cleanly, flag it in QC.
- **Contrast and saturation:** restore a natural baseline. AI-generated frames often arrive over-saturated or washed out; bring them to a neutral starting point before grading.
- **Shot matching:** adjacent shots in one scene must match in exposure and white balance. A viewer notices a brightness jump before they notice a color choice.

## Stage 2 — Look (choose the feeling)
- Define the look in the Visual Direction Sheet **before** grading: palette (2–3 main colors), mood (warm/cool, high/low contrast), and saturation level.
- The look serves the story, not the tool. A calm explainer and a suspense scene do not share a look.
- Grade one hero shot first, get it approved (or verify it against the reference), then match the rest of the video to it. Never grade shot by shot without a reference frame.

## Stage 3 — LUT (apply consistently)
- A LUT is the **last** step, applied identically to all corrected shots. It is a finishing pass, not a fix.
- Record the exact LUT name/file and strength (never above 100% unless the look demands it; 50–80% is usually enough).
- If a shot looks wrong under the LUT, correct the shot — do not add a second LUT on top.
- Keep the LUT file with the project files so a re-export reproduces the same look.

## Consistency rules across shots
- **One palette per video.** The 2–3 main colors from the Visual Direction Sheet appear in every scene; a new color needs a reason.
- **Skin tones stay natural.** No look may push faces green, magenta, or orange. Check faces on a vectorscope when available; otherwise check on a calibrated phone screen.
- **Graphics and captions use the same palette.** On-screen text, cards, and lower thirds draw from the video palette — never introduce a new accent color in the graphics alone.
- **Day/night and location changes are deliberate.** If the scene changes time of day, the color shift must be visible and motivated, not accidental.
- **AI-generated frames:** check each frame for color drift between shots of the same scene; regenerate or correct the outlier rather than letting the palette wander.

## Color QC checklist
- [ ] Every shot corrected (exposure, white balance) before the look was applied.
- [ ] One hero reference frame; all shots matched to it.
- [ ] Palette is consistent across shots, graphics, and captions.
- [ ] Skin tones natural in every shot with a face.
- [ ] No crushed blacks or clipped highlights in the final export.
- [ ] LUT name and strength recorded in the project state.
