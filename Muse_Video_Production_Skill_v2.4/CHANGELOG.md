# Changelog

## v2.4 — Professional Production Specs
- Added `references/EXPORT_SPECS.md`: per-platform export table (resolution, H.264 High Profile, bitrate, frame rate, AAC audio, loudness targets −14 LUFS YouTube / −16 LUFS TikTok & Reels) with an explicit honesty note that platforms normalize and TikTok/Instagram publish no official loudness target.
- Added `references/THUMBNAIL_SYSTEM.md`: thumbnail rules (1280×720, <2 MB, one subject, max 3–4 words, safe zones, mobile legibility, CTR mistakes) plus a per-channel template.
- Added `references/CAPTION_SPEC.md`: caption spec (size as % of video height, stroke/shadow, lower-third safe area, max ≈ 20 CPS, word-by-word highlight rules) with a sample SRT block.
- Added `references/FACT_CHECK.md`: pre-production fact-check workflow (every number with a source, every quote checked) plus a strict religious-content appendix (ayah with full tashkeel from a verified source; hadith sahih/hasan only with collection, number, and grading).
- Added Egyptian voice direction to `references/AUDIO_AND_ELEVENLABS.md`: common TTS pronunciation pitfalls (hamza, taa marbuta, numbers as words, phonetic loanwords), voice persona direction, and a hard chunk-by-chunk verification rule for generated voiceovers.
- Added `references/COLOR_WORKFLOW.md`: correction first, then look, then LUT, with cross-shot consistency rules.
- Added `references/SERIES_BRAND_KIT.md`: brand-kit / series-bible template for recurring daily series (fixed intro/outro, visual identity, episode checklist).
- Added script craft to `SKILL.md` §3: 3 hook formulas, retention structure (open loop + pattern interrupt every 8–10 seconds), and Arabic VO timing math (≈ 130–150 words/minute).
- Added generation-prompt engineering to `SKILL.md` §4: negative prompts, fixed seeds, and common AI defect fixes (hands, text in images, distorted faces).
- Added a code-based editing path (ffmpeg / Remotion) to `references/PLATFORM_ROUTER.md` and `references/PLATFORMS.json`; added a `notes` field to `PLATFORMS.json` clarifying it is a discovery list, not a spec table.
- Added Amiri font (Regular + Bold + OFL) under `fonts/Amiri/` for Quranic text cards; registered in `fonts/font_manifest.json` and `fonts/FONT_GUIDE.md`; referenced from `SKILL.md` §7.
- Fixed `fonts/font_manifest.json`: the 5 Alexandria static paths now correctly include `static/`.
- Merged `references/VISUAL_REFERENCE_SYSTEM.md` into `references/VIDEO_STYLE_AND_REFERENCE_LIBRARY.md` ("Working rules for analyzing a reference") and deleted the redundant file.
- Fixed `fonts/Alexandria/README.txt` with a top note: only 5 static weights are actually bundled.
- Removed the UTF-8 BOM from `audio_assets/ASSET_REGISTER_TEMPLATE.csv` (first column now reads exactly `asset_id`).
- Added acceptance Test F to `TEST_PLAN.md` covering the new export-spec table, thumbnail system, caption spec, fact-check workflow, and chunk-verified Egyptian voiceover.
- Linked the new references from `SKILL.md` (§3, §8, §9, §11), `references/PRODUCTION_QC.md`, and `references/PUBLISHING_METADATA.md`.
- Added `references/EXAMPLE_PROJECTS.md`: a 10-type kickoff menu (motion graphics video, educational video, Instagram Reels, TikTok video, YouTube Short, ad video, documentary, story/animation, long YouTube video, religious/reflective video) — `SKILL.md` §1 now offers this menu with «عايز تعمل أنهي نوع فيديو؟» when the user has no idea yet, and the landing page has a matching «10 أنواع فيديو تقدر تعملها» section.
- Added `references/MOTION_PRINCIPLES.md` (keyframes, easing, kinetic typography, Shorts motion durations) and `references/ANALYTICS_LOOP.md` (CTR, retention curve, drop-off thresholds, feed-one-lesson-forward loop), linked from `SKILL.md` (§8, §12), `references/PRODUCTION_QC.md`, and `references/PUBLISHING_METADATA.md`; added acceptance Test G covering the 10-types kickoff menu.

## v2.3 — Muse Audio Studio
- Added a full sound-design workflow covering dialogue, music, ambience, Foley, designed effects, silence, timeline, mix, and audio QC.
- Added official reference links and item/plan-specific licensing checks for YouTube Audio Library, Mixkit, Pixabay, and ElevenLabs.
- Added audio scene-map template, audio handoff section inside the scene-map template, and CSV asset metadata register.
- Added explicit restrictions against redistributing isolated stock assets or turning generated ElevenLabs outputs into a shared sound library.
- Integrated Muse Audio Studio into the core production workflow.
- Preserved v2.2 visual reference system, publishing metadata, fonts, and production hardening.


## v2.2 — Video Style & Reference Library
- Added the exact visual-reference kickoff question: user reference or ten suggested examples.
- Added a project-specific workflow for curating ten real video references, with verified links, previews where available, evidence levels, and a top-three recommendation.
- Added ten clearly labeled starter style archetypes as fallback creative directions, never misrepresented as real videos.
- Added a reusable user reference index template with provenance, analysis status, rights notes, and project relevance.
- Added approval gates and originality safeguards before production.
- Preserved v2.1 bundled Alexandria and IBM Plex Sans Arabic font files and all existing production safeguards.

## v2.1 — Bundled Arabic Typography
- Added the original Alexandria and IBM Plex Sans Arabic TTF font files.
- Included the corresponding OFL license files.
- Added a practical font registration, Arabic shaping, RTL, and render-verification guide.
- Integrated the typography system into the production workflow and QC expectations.
- Restored the detailed platform router, publishing metadata guide, platform discovery registry, and sample production assets from v1.3.

## v2.0 — Production Hardening
- Consolidated the end-to-end production workflow into one skill entry point.
- Added mandatory production QC with severity levels and truthful pass/not-checked reporting.
- Added tool discovery, capability verification, cost approval, failure handling, and execution honesty.
- Added character/scene continuity, asset planning, editing/post-production, Arabic RTL caption checks, export validation, and project-state guidance.
- Retained topic discovery, adaptive kickoff, audio-source interview, ElevenLabs safeguards, visual reference analysis, and platform-specific publishing metadata.
- Added a three-project acceptance test plan.

## v1.3 and earlier
- Added platform-specific publishing metadata and adaptive kickoff/topic discovery.
- Established all-video production scope, mixed creative direction, and real/licensed plus AI audio pathways.
