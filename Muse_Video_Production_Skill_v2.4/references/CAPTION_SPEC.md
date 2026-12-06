# Caption Specification

Captions are the core of short-form video: most viewers watch on mute first, and the caption is what keeps them. This spec applies to burned-in captions (rendered into the video) and to SRT/VTT sidecars.

## Typography
- **Font:** Alexandria Bold for Arabic captions (bundled in `fonts/`); IBM Plex Sans Arabic for body-level subtitle text when a lighter weight is needed. Never use an unverified fallback font for Arabic — shaping and joining break silently.
- **Size (burned-in):** caption text height ≈ **6–8% of video height** for vertical 1080×1920. That is roughly 65–85 px cap-height area on a 1920 px tall frame — large enough to read at arm's length on a phone, small enough to leave the picture visible. For horizontal 1920×1080, use ≈ 5–7% of video height.
- **Weight:** Bold. Regular weight disappears over moving video.
- **Stroke and shadow:** outline (stroke) ≈ **8–12% of the font size** in a dark color, plus a soft drop shadow. The caption must stay readable over any frame — bright sky, white wall, dark night — without a background box. If a card/box is used instead, it must be a consistent brand card, not a per-word box.
- **Color:** white text with a dark stroke is the default. One accent color (brand gold or equivalent) is reserved for the highlighted word only — see below. Never use more than two text colors in one caption line.

## Position and safe area
- **Position:** lower third, centered, sitting above the platform UI. Keep captions clear of:
  - the bottom ~12% of the frame (platform buttons, progress bar, description overlay);
  - the top ~8% (channel branding / platform UI);
  - the right edge on vertical video (like/comment/share rail).
- **Safe margins:** at least 5% of frame width on each side; at least 10% of frame height from the bottom edge.
- **Line breaks:** break on sense units (a phrase, not a word count). Never split a word across lines, never break a name or a number from its unit.

## Reading speed
- **Maximum ≈ 20 characters per second (CPS)** including spaces. If a line needs more than that, shorten the wording — never speed up the display beyond the limit.
- **Maximum words per line:** 2–4 words for vertical short-form (one short phrase); 5–7 words for horizontal long-form subtitles.
- **Minimum on-screen duration:** 0.8 seconds per caption event, even for a single word. Shorter than that is a flash, not a caption.
- **Maximum on-screen duration:** one caption event should not sit unchanged for more than ~6 seconds; re-split long sentences.

## Word-by-word highlight
- Highlight **one word at a time**, in sync with the spoken word: the word appears (or changes color) at the exact moment it is spoken, and returns to normal when the next word is highlighted.
- Highlight color: one fixed accent color for the whole video (for example brand gold). Never highlight two words at once, never highlight a whole line, and never change the accent color mid-video.
- The highlighted word is the word being spoken — not the most "important" word in the sentence. Highlight follows speech, not emphasis.
- Verify highlight timing against the actual audio, not the script. A highlight that is one word late is worse than no highlight.

## Arabic-specific rules
- Verify shaping, letter joining, hamza forms, and RTL order in the rendered output — do not trust the editor preview.
- Numerals: use Western numerals (0–9) in captions unless the channel style explicitly uses Eastern Arabic numerals (٠–٩); never mix both in one video.
- Mixed Arabic/Latin words: check the bidi order on render; a Latin brand name inside an Arabic line must not flip the word order.
- Punctuation sits at the correct RTL edge; test with a real render, not a text mockup.

## SRT sidecar format
- One caption event per line group, timed to the audio (not the script).
- Timestamps in `HH:MM:SS,mmm` format.
- Maximum 2 lines per event, 42 characters per line for horizontal, 32 for vertical.

### Sample SRT block
```srt
1
00:00:00,400 --> 00:00:02,100
إزاي الجمل بيشرب

2
00:00:02,100 --> 00:00:04,300
100 لتر مية في 10 دقايق؟
```

## Caption QC checklist
- [ ] Every word matches the actual audio (not the script draft).
- [ ] No caption event exceeds ~20 CPS; no line exceeds the word limit.
- [ ] Highlight follows the spoken word, one word at a time, one accent color.
- [ ] Stroke/shadow keeps text readable over the brightest and darkest frames.
- [ ] Captions stay inside the safe area on a real phone render.
- [ ] Arabic shaping, joining, RTL order, and numerals verified on render.
- [ ] SRT (when delivered) matches the burned-in timing exactly.
