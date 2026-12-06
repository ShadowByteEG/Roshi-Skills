# Bundled Arabic typography system

This release includes the actual font binaries and their SIL Open Font License (OFL) files.

## Default roles
- **Alexandria** — display headlines, scene titles, short emphasis text, and branded title cards.
- **IBM Plex Sans Arabic** — body copy, captions, subtitles, explanatory text, and dense on-screen information.
- **Amiri** — Quranic text cards and classical religious text, always with full tashkeel. Never use Alexandria or IBM Plex for an ayah card; Amiri is the Quranic face of the package. See `references/FACT_CHECK.md` for the religious-content rules.

## Included files
- Alexandria: Regular, Medium, SemiBold, Bold, ExtraBold, and Variable weight.
- IBM Plex Sans Arabic: Regular, Medium, SemiBold, and Bold.
- Amiri: Regular and Bold — for Quranic text cards only.
- Each family folder includes its OFL license text. Keep the license with redistributed font files.

## Implementation
1. Extract the font folders from this skill package.
2. Register/install the TTF files in the actual editor, renderer, or generation environment.
3. Set Alexandria as the preferred Arabic display family and IBM Plex Sans Arabic as the preferred Arabic text/caption family.
4. If a project includes Latin text, use a compatible Latin family already available in the production environment; do not assume these Arabic font files cover every glyph needed.
5. Export a short typography test containing Arabic letters in connected positions, hamza forms, punctuation, Arabic and Western numerals, and mixed Arabic/English words.
6. Inspect the rendered result at the target mobile size and confirm shaping, RTL order, line breaks, weight, and font embedding.

## Fallback and honesty
The presence of font binaries in this ZIP does not automatically install them in a separate cloud editor or agent runtime. Muse must check whether the current tool can access/register local fonts. If not, report the exact limitation and request installation or an authorized upload. Do not claim that the final video used these fonts unless the render was verified.
