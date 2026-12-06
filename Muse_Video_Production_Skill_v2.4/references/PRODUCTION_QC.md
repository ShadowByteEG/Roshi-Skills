# Production Quality Control

Run checks that match the deliverable and the capabilities actually available. Record pass/fail/not-checked; do not mark untested items as passed.

## Severity
- Critical: broken/corrupt export, missing scenes/audio, wrong deliverable, serious rights/privacy issue, materially false information. Do not deliver as final.
- Major: continuity break, unintelligible dialogue, incorrect key text, severe artifacts, wrong aspect ratio/runtime, sync failure. Fix before approval.
- Minor: small visual/audio inconsistency or polish issue that does not materially harm comprehension. Fix when practical or disclose.

## Creative review
- Hook earns attention quickly and matches the promise.
- Story/message is understandable and logically ordered.
- No dead air, repetitive shots, filler, or confusing transitions.
- Ending/payoff and CTA are clear and appropriate.
- Facts, numbers, and quotes were verified before production per `references/FACT_CHECK.md` (every claim has a written source; religious content follows the appendix rules).

## Visual review
- Subject identity, wardrobe, props, locations, and screen direction remain consistent.
- Framing, focus, exposure, lighting, and color are coherent.
- No obvious generation artifacts, malformed hands/faces, warped products, flicker, unwanted text, or unstable geometry.
- Text is spelled correctly, readable on mobile, and inside safe areas.
- Reframing does not crop essential action or captions.
- Motion follows `references/MOTION_PRINCIPLES.md`: entrances ease out, text is still while being read, and no stretch longer than ~10 seconds looks and sounds identical to the stretch before it.

## Audio review
- Dialogue is intelligible; no clipping, severe noise, clicks, or abrupt cuts.
- Voice identity and delivery are consistent.
- Speech and mouth movement are synchronized where applicable.
- Music/effects do not mask speech; levels are balanced.
- Pronunciation and rights are checked or explicitly marked not checked.

## Typography and localization review
- Confirm Alexandria is used for Arabic display headlines and IBM Plex Sans Arabic for body/captions when the renderer supports them.
- Confirm the actual font files were registered/embedded; do not infer use from files merely being present in the ZIP.
- Verify Arabic joining, RTL order, punctuation, numerals, mixed Arabic/Latin text, line wrapping, and subtitle readability.

## Technical review
- File exists at the claimed location and opens/plays.
- Duration, dimensions, aspect ratio, frame rate, codec/container, and audio properties match the requested export — check against `references/EXPORT_SPECS.md` (codec, bitrate, and loudness targets), not from memory.
- No missing frames, black gaps, corrupted sections, or unintended silent sections.
- Captions/subtitles match the final cut and timing.

## Platform review
- Check current requirements for the target platform and placement (start from `references/EXPORT_SPECS.md`, then verify).
- Confirm cover/thumbnail, title, description, hashtags, tags/keywords, CTA, disclosures, and safe areas as applicable. Check the thumbnail against `references/THUMBNAIL_SYSTEM.md` (size, one subject, 3–4 words, safe zones, mobile legibility).
- Produce separate crops/versions when needed; do not assume one export fits every placement.

## Handoff report
List checks performed, defects found, fixes made, remaining limitations, and any checks not possible with available tools.
