# Motion Principles

Motion is a meaning tool, not decoration. Every move on screen must help the viewer understand, feel, or stay — otherwise it is noise. Use this file when planning transitions, animated diagrams, kinetic typography, or any movement in the edit.

## Keyframes: move on purpose
- Keyframe the **story beats**, not every frame: a pose at the start of an idea, a pose at its end, and let the software interpolate between them.
- Hold a pose long enough for the eye to land: a static frame should stay still for at least **0.8–1 second** before anything else moves, or the viewer never registers what changed.
- One thing moves at a time. If the diagram, the caption, and the camera all move together, the viewer tracks none of them. Sequence the moves: diagram first, then the number, then the caption.
- Match the move to the meaning: things that grow (a counter, a bar) scale up; things that arrive (a new idea) slide in from the side the eye is already moving toward; things that leave fade or slide out — never just vanish.

## Easing: how movement feels
- **Ease-out for entrances** (fast start, gentle stop): text and objects arriving on screen. This is the default for almost everything — it feels natural because real objects decelerate as they stop.
- **Ease-in for exits** (gentle start, fast finish): objects leaving the screen. Do not ease-out an exit — it looks like the object is hesitating.
- **Ease-in-out for travel** (slow–fast–slow): an object moving across the screen from one place to another, or a camera move.
- **Linear only for mechanical motion**: counting numbers, a progress bar, a scrolling ticker, a rotating loader. Linear motion on organic subjects looks robotic.
- Never use the software's default easing blindly: check what it actually is. A "smooth" preset that eases both ends makes short pops feel sluggish.

## Motion durations (Shorts and vertical video)
- Transition between ideas: **0.2–0.4 seconds**. Longer feels slow; shorter feels like a glitch.
- Text pop / word highlight: **0.15–0.3 seconds** per word — in sync with the spoken word (see `references/CAPTION_SPEC.md`).
- A single animated diagram move (e.g. an umbrella opening, a cell expanding): **0.5–1.5 seconds**, so the viewer sees the change happen.
- A shot or scene should not stay visually identical for more than **~10 seconds** in a Short — change something (a new visual, a number on screen, a camera move) to interrupt the pattern (see `SKILL.md` §3, retention structure).
- Total motion per second of video: if more than half the screen is moving for more than half the runtime, the video feels frantic. Stillness is part of the rhythm.

## Kinetic typography
- The word the viewer hears is the word that lights up — never highlight a word before it is spoken or after it has passed.
- Maximum **2–4 words on screen at once** in vertical video; one keyword highlighted at a time. A full sentence on screen competes with the voice instead of supporting it.
- Text that is being read must be **still** while it is read. Never slide, bounce, or scale a caption while the viewer is reading it — move it between lines, not during them.
- Size the highlighted word by importance, not by decoration: the number or the keyword is biggest; everything else stays quiet.
- Arabic kinetic type: verify shaping and joining survive the animation (letters must stay connected); test the rendered frame, do not trust the editor preview.

## Common motion mistakes
- Everything moving at once (diagram + caption + camera + background).
- Easing that fights the action (ease-out exits, linear organic moves).
- Motion with no story job: a zoom, spin, or bounce added "because it looks cool".
- Text moving while the viewer reads it.
- A transition longer than the idea it connects.
- Inconsistent speed: one scene snappy, the next sluggish, with no reason.

## QC hook
Check motion in `references/PRODUCTION_QC.md` (Visual review): entrances ease out, text is still while being read, and no stretch longer than ~10 seconds looks and sounds identical to the stretch before it.
