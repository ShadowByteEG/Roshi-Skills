# Platform routing policy

## Route by production need
- Text-to-video: create a new moving scene from a written prompt.
- Image-to-video: animate a user-provided or approved still image.
- Video-to-video: transform or restyle existing footage.
- Voice: narration, character dialogue, dubbing, or speech repair.
- Music: original score or licensed music.
- Sound effects: ambience, Foley, impacts, transitions.
- Editing: timeline assembly, captions, color, audio mix, export.
- Upscaling/repair: improve resolution or repair supported defects.

## Selection score
Score each candidate 1–5 on:
- fit to shot/task;
- output quality;
- control over motion and camera;
- identity/scene consistency;
- duration and aspect-ratio support;
- audio support;
- rights/commercial terms;
- watermark/export constraints;
- cost and credit efficiency;
- accessible interaction path.

Do not select solely by popularity. The best tool for one shot may not be the best for another.

## Known discovery candidates (not endorsements or guaranteed availability)
Check official current documentation before use:
- Video generation: Runway, Kling AI, Luma Dream Machine, Google Veo, OpenAI Sora.
- Voice and speech: ElevenLabs and other authorized speech providers.
- Editing: DaVinci Resolve, Adobe Premiere Pro, CapCut, and accessible web editors.
- Code-based editing and assembly: ffmpeg for cutting, concatenation, scaling, overlays, caption burn-in, audio mixing, loudness normalization (`loudnorm`), and delivery encodes; Remotion (React + code) for programmatic motion-graphics videos with frame-accurate timing. Use the code path when the edit is rule-based, repeatable, or needs exact timing that a GUI timeline makes slow — for example daily Shorts with a fixed template. Verify the installed ffmpeg build and the Remotion version before promising either.
- Music/SFX: licensed libraries and providers that explicitly permit the intended use.

This list is a discovery starting point, not a promise that the agent has accounts, API access, free credits, or permission to operate any service.

## Approval and privacy
- Existing authorized integrations may be used within their granted permissions.
- Publicly accessible platform pages may be researched without implying that generation is available.
- Before uploading private footage, faces, voices, unreleased scripts, or sensitive material to a new provider, obtain user permission.
- Permanent registry changes require user approval.
