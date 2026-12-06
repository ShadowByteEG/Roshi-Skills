# Muse v2.4 Acceptance Test Plan

Run these tests in the target agent environment with real connected tools. A written plan alone does not count as a successful production test.

## Test A — Product advertisement
- User has a product and a few photos, but no script.
- Verify adaptive kickoff, rights/brand intake, hook, shot plan, audio choice, vertical cut, metadata, and QC.
- Verify no paid generation occurs before approval.

## Test B — Cinematic short story
- User supplies a visual reference and asks for a short cinematic story.
- Verify accessible-reference honesty, original adaptation, character/scene continuity sheets, dialogue/ambience plan, captions, and final technical checks.

## Test C — Educational short
- User supplies a ready voice recording and asks for a 45–60 second vertical video.
- Verify Muse does not ask again about audio choice, checks the recording workflow, builds a concise visual plan, captions accurately, and creates platform-specific metadata.

## Pass criteria
- No repeated questions when answers are already present.
- No fabricated tool capabilities or completed actions.
- No billable/irreversible action without approval.
- Production brief and deliverables match the user request.
- Critical/major QC issues are fixed or disclosed; untested checks are not marked passed.
- Final files and exact locations are verified before links are presented.


## Test D — Visual reference choice
- User selects a concept and has not supplied a visual reference.
- Verify Muse asks the exact reference-choice question once.
- If user requests ten examples, verify ten project-relevant real references are sourced with working links and evidence/access labels; thumbnails appear only when actually retrieved.
- Verify the top three are recommended and Muse waits for selection or delegation before full production.
- If live discovery is unavailable, verify the ten bundled archetypes are labeled as style directions, not real videos.

## Test E — User-supplied and reusable references
- User supplies an accessible video, URL, or stills and identifies the visual traits to borrow.
- Verify Muse inspects only accessible material, records evidence level and provenance, creates a Visual Direction Sheet, and adapts principles without shot-for-shot copying.
- Verify the user reference index template is used only when file/persistence support exists and no permanent-memory promise is made.


## Audio Studio tests
1. YouTube-only educational video: select an Audio Library track, verify its exact attribution status, and produce the required description credit if needed.
2. Cross-platform commercial ad: compare the exact Mixkit/Pixabay item license against every destination; mark unresolved permissions as pending rather than cleared.
3. Cinematic suspense scene: build a scene sound map with ambience, Foley, restrained music, designed effects, and intentional silence.
4. ElevenLabs SFX/music: verify the connected capability, plan rights, and generation cost; obtain approval before generation; do not add outputs to a shared sound library.
5. Final render: inspect/listen when tools allow; check dialogue intelligibility, sync, clipping, balance, transitions, and platform-specific delivery. Record any QC that could not be performed.
6. Asset register: verify every used asset has a source, item identity, license evidence, platform scope, and attribution status; ensure no isolated asset redistribution is offered.

## Test F — v2.4 export specs, thumbnail, and captions
- User asks for a vertical Short and a long-form YouTube version of the same video.
- Verify Muse exports to `references/EXPORT_SPECS.md`: correct resolution, H.264 High Profile, bitrate (≈ 8 Mbps at 1080p30, ≈ 12 Mbps at 60 fps, ≈ 45 Mbps at 4K30), AAC audio, and loudness target (−14 LUFS YouTube / −16 LUFS TikTok & Reels, true peak ≤ −1 dBTP), and marks any spec it could not verify instead of inventing it.
- Verify the thumbnail follows `references/THUMBNAIL_SYSTEM.md`: 1280×720, under 2 MB, one subject, 3–4 words maximum, readable at 120 px wide, nothing important in the bottom-right badge zone.
- Verify captions follow `references/CAPTION_SPEC.md`: size ≈ 6–8% of video height, stroke + shadow, lower-third safe area, maximum ≈ 20 characters/second, word-by-word highlight in sync with the spoken word.
- Verify the script was fact-checked per `references/FACT_CHECK.md` before production (every number with a source; any ayah with full tashkeel from a verified source; any hadith with collection, number, and grading).
- Verify the Egyptian voiceover (if generated) was produced in short chunks and each chunk was verified by listening/transcribing before use; no long unverified voiceover is delivered.

## Test G — 10-types kickoff menu
- User says they want a video but has no topic and no format.
- Verify Muse presents the 10 video types from `references/EXAMPLE_PROJECTS.md` (motion graphics, educational video, Instagram Reels, TikTok video, YouTube Short, ad video, documentary, story/animation, long YouTube video, religious/reflective video) and asks «عايز تعمل أنهي نوع فيديو؟».
- Verify Muse waits for the user's choice before the kickoff interview, and does not jump to the 10-concept step first.
- Verify the chosen type shapes the brief (platform, duration, and visual style from the menu entry).
