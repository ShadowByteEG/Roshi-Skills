# Thumbnail System

The thumbnail is half the battle on YouTube: it is the first thing a viewer judges, before the title. Treat it as a designed deliverable, not a video still. For Shorts, the thumbnail still matters — it is the cover in search, on the channel page, and in the Shorts shelf.

## Technical baseline
- **Size:** 1280×720 px (16:9). Minimum width 640 px.
- **File size:** under 2 MB.
- **Format:** JPG or PNG (JPG for photos, PNG when crisp text/edges matter).
- **Safe zones:** keep the subject and all text clear of the bottom-right corner, where YouTube places the duration badge, and clear of the outer ~5% edge on all sides. Test legibility at 120 px wide — that is roughly how small it appears on a phone feed.
- **One thumbnail per video, one design system per channel.** Same layout, same fonts, same color logic; only the hook text and the subject change. A viewer should recognize the channel before reading anything.

## Composition rules
- **One clear subject.** One face, one object, or one action. Two competing subjects split attention and lose the click.
- **Rule of thirds.** Place the subject's eyes or the key object on a third-line intersection, not dead center, unless the design system says otherwise.
- **Face rules (when a face is used):** one face, large, expressive, looking toward the viewer or toward the text. Never use a face that is small, blurry, or cut off at the eyes.
- **Contrast first.** The subject must separate from the background at a glance: light subject on dark background or the reverse. If the frame is busy, darken or blur the background behind the subject.
- **Depth:** a subtle drop shadow or outline behind the subject and text keeps them readable over any background. Never let text sit directly on a busy texture without a backing shape or shadow.

## Text rules
- **Maximum 3–4 words.** The thumbnail is not the title; it is the hook. If the title already says it, the thumbnail must not repeat it word for word.
- **Minimum mobile-readable size:** the smallest word must still be readable when the thumbnail is 120 px wide on a phone. As a rule, the main hook word should occupy at least 25–30% of the thumbnail height.
- **Font:** Alexandria Bold or ExtraBold for Arabic display text (bundled in `fonts/`). One font, one weight, one color for the hook; a second color only for a single accent word.
- **Contrast ratio:** text must pass at a glance — dark text on a light card, or light text with a strong outline/shadow on a dark image. Never use thin weights, low-contrast color pairs (for example yellow on white), or more than two text colors.
- **No clickbait the video cannot pay off.** The thumbnail's promise must be true in the first 30 seconds of the video. A misleading thumbnail buys one click and loses the subscriber.

## CTR mistakes to avoid
- More than 4 words, or a full sentence on the thumbnail.
- Tiny text that disappears on mobile.
- Clutter: three faces, five objects, arrows everywhere, five colors.
- A random video frame with no design — no subject hierarchy, no text, no contrast.
- Red arrows/circles used as a crutch on every thumbnail; they stop working when everything screams.
- Repeating the exact title text instead of complementing it.
- Faces with exaggerated shock expressions that do not match the video's tone.
- Ignoring the duration badge: key text or the subject's face hidden under it.

## Thumbnail QC checklist
- [ ] 1280×720, under 2 MB, correct format.
- [ ] One subject, readable at 120 px wide.
- [ ] Hook text is 3–4 words, mobile-readable, high contrast.
- [ ] Nothing important in the bottom-right badge zone or the outer 5% edge.
- [ ] Text does not duplicate the title verbatim.
- [ ] The promise in the thumbnail is true in the video.
- [ ] Consistent with the channel's thumbnail system (layout, fonts, colors).

## Channel thumbnail system (fill in per channel)
Record the channel's fixed template once, then reuse it:
- Layout: [e.g. subject right, hook text left, logo top]
- Background treatment: [e.g. solid brand color / blurred frame / scene still]
- Hook font, weight, size, color: [e.g. Alexandria ExtraBold, gold]
- Accent color and where it is used: [e.g. deep red for one word only]
- Logo/wordmark placement: [e.g. top corner, small, never on the subject]
- What never changes: [layout, fonts, colors] — What changes per video: [subject, hook text]
