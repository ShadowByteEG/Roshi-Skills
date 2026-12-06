# Muse Video Production Skill v2.4

A professional end-to-end video production skill for agents. The package includes adaptive project kickoff, topic discovery, visual reference workflow, publishing metadata, production quality controls, Arabic font resources, and the new Muse Audio Studio workflow.

## Install
Install the complete `Muse_Video_Production_Skill_v2.4` folder as one skill directory. Do not separate `references`, `fonts`, `examples`, or `audio_assets` from the skill. The skill defines workflow; it does not grant external tool access.

## Key additions in v2.4
- Export specs per platform (`references/EXPORT_SPECS.md`): resolution, H.264 High Profile, bitrate, frame rate, AAC audio, and loudness targets.
- Thumbnail system (`references/THUMBNAIL_SYSTEM.md`) and caption spec (`references/CAPTION_SPEC.md`) with a sample SRT block.
- Fact-check workflow (`references/FACT_CHECK.md`) with a strict religious-content appendix (ayah with full tashkeel from a verified source; hadith sahih/hasan only).
- Egyptian voice direction with TTS pitfalls and chunk-by-chunk verification; color workflow (correct, then look, then LUT); series brand-kit template.
- Script craft (hook formulas, retention structure, Arabic VO timing math) and generation-prompt engineering (negative prompts, fixed seeds, AI defect fixes).
- Amiri font for Quranic text cards; fixed font-manifest paths; merged the redundant visual-reference file; removed the CSV BOM.

## Package map
- `SKILL.md` — core instructions.
- `references/` — detailed workflows and platform guidance.
- `fonts/` — Alexandria, IBM Plex Sans Arabic, and Amiri files and licenses.
- `examples/` — brief, storyboard, reference, and audio templates.
- `audio_assets/` — metadata register template and storage guidance.

## Validation
See `TEST_PLAN.md`. Tool availability, current platform specs, external licenses, and actual audio/video rendering must be verified in the target agent environment.

## License
This skill is released under the MIT License — see `LICENSE` in the repository root.
