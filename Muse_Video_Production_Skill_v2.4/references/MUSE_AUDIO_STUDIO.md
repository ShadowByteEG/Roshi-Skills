# Muse Audio Studio

**Purpose:** Treat music, dialogue, ambience, Foley, transitions, and designed effects as an intentional sound department in every video project. This is a workflow and tracking system; it does not grant access to audio libraries, ElevenLabs, download tools, DAWs, or editing/rendering tools.

## 1. Build the scene-level sound map

For each scene/shot, identify only the sounds that serve the story or message:

- Dialogue / voice-over (speaker, language/dialect, delivery, timing)
- Music (emotional purpose, energy, instrumentation, tempo/density, entry/exit)
- Ambience (room tone, street, weather, crowd, nature, machinery)
- Foley (footsteps, clothing, object handling, doors, impacts)
- Designed effects (risers, hits, drones, whooshes, transitions, surreal/sci-fi textures)
- Intentional silence (what should be absent, and why)

Do not fill every gap with sound. Silence and natural production sound are valid creative choices.

## 2. Search in a sensible order

Choose sources according to destination platform, commercial use, and exact asset license. Verify the current item-level license before download/use.

1. **YouTube Audio Library** — first choice when the deliverable is YouTube-only. Access through YouTube Studio. Check the specific track's license column; if Creative Commons attribution is required, copy the exact attribution text into the video description. YouTube states that only assets from its own Audio Library are known to it as copyright-safe; do not generalize that assurance to other libraries or platforms.
   - Official guide: https://support.google.com/youtube/answer/3376882
   - Library: https://www.youtube.com/audiolibrary
2. **Mixkit** — useful for stock music and sound effects. Check the asset type and its license separately: the free stock-music license has restrictions (including TV/radio broadcasts, video games, and CDs/DVDs); the free sound-effects license has its own terms. Do not assume music and SFX share identical permissions.
   - License overview: https://mixkit.co/license/
   - Music license: https://mixkit.co/license/modal/musicFree/
   - SFX license: https://mixkit.co/license/modal/sfxFree/
3. **Pixabay** — useful for music and sound effects under the Pixabay Content License. The summary allows free use and adaptation without required attribution, but prohibits standalone redistribution and notes that third-party rights may still apply. Review the full license and the individual asset page.
   - License summary: https://pixabay.com/service/license-summary/
   - Music: https://pixabay.com/music/
   - Sound effects: https://pixabay.com/sound-effects/
4. **ElevenLabs** — use for custom generated sound effects, voice, or music only when the current connected product/API supports the task and the user's plan permits the intended use. Verify plan-specific commercial rights and current model terms before generating.
   - Sound effects terms: https://elevenlabs.io/creative-terms
   - Music terms: https://elevenlabs.io/music-terms

The list is a set of candidate sources, not a promise that a particular track, API, region, or download method is available. Prefer official source pages and direct item pages over third-party reposts.

## 3. Generate only what the libraries cannot provide

When searching does not find a suitable sound, write a specific generation brief: scene context, sound source, action, texture, distance, space/reverb, intensity, duration, start/end behavior, loop requirement, and exclusions. Use the exact supported generation tool discovered at runtime. Never imply a generated asset exists until the tool returns it.

Before a billable generation: verify account connection, supported capability, plan/credits, estimate if available, intended rights, and obtain explicit approval. Do not assume that ElevenLabs voice, music, and sound-effects features share the same plan entitlements or licensing terms.

## 4. Construct the audio timeline and mix

- Place dialogue/voice-over first; protect intelligibility.
- Add ambience to establish place and continuity; avoid looping artifacts.
- Add Foley only when it reinforces visible action or tactile realism.
- Add effects at motivated story beats; avoid decorative overuse.
- Add music after the scene's emotional rhythm is clear; duck it under speech and important effects.
- Use fades and room tone to avoid abrupt cuts. Check phase, mono compatibility, clipping, distortion, noise, and peaks.
- Keep separate stems when the editor supports them: dialogue, music, ambience, Foley, designed SFX.
- Set loudness/true-peak targets from the current delivery specification for the platform and format; do not hardcode a universal target.

## 5. Audio quality control

Listen to the final render when a playback/inspection capability is available. Review on headphones and ordinary speakers when possible. Check:

- dialogue intelligibility and consistent voice identity
- Egyptian Arabic pronunciation, names, numbers, pauses, and emotional delivery
- sync between speech, mouth movement, and visible actions
- music/effect balance and masking
- clicks, pops, breaths, harsh sibilance, clipping, distortion, noise, abrupt edits, and unnatural loops
- stereo image and mono fold-down where relevant
- correct ending/fade and no unintended silence or leftover audio
- item-level rights, required attribution, platform restrictions, and proof retained

If the runtime cannot play or inspect the final audio, state that listening QC was not performed. Do not report it as passed.

## 6. Audio asset register and reuse rules

Use `../audio_assets/ASSET_REGISTER_TEMPLATE.csv` as a metadata register. Store a row for every source or generated asset used or seriously considered. Include source URL, exact item title/creator, asset type, download/generation date, project, intended platforms, license name/version, commercial permission status, attribution text, restrictions, evidence/screenshot or saved license reference, and verification status. Record unknown fields as `unknown`; never infer a license.

The register is not itself a license and does not make an asset reusable. Before reuse, re-check that the license covers the new project, destination, territory, client, monetization, and current terms. Keep proof of the license and item page at the time of acquisition where allowed.

**Do not create a public or shared stock library from downloaded third-party assets.** Keep licensed source assets private and use them only as permitted in a larger finished production. Do not redistribute isolated files or provide them as a downloadable sound pack. Respect any source-specific restrictions.

For ElevenLabs outputs, the register may record metadata and internal project provenance. Do not place generated Sound Effects outputs into a shared sound library or make them available as isolated samples. ElevenLabs Music terms also restrict compiling outputs into a Music Library; internal project storage/use is distinct from making a library available to others. Check the current terms before every use.

## 7. Required handoff

For each completed video, provide an audio handoff containing:

- audio plan and scene/shot sound map
- source/asset register entries and license status
- attribution text required for publication
- mix/stem filenames and formats if actually created
- QC checks performed and any checks not possible
- unresolved rights or technical risks

Never label an item `cleared` unless the exact source, item, license, destination, and applicable restrictions have been verified. Use `pending verification`, `restricted`, or `unknown` otherwise.
