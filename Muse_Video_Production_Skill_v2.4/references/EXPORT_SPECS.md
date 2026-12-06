# Platform Export Specifications

Use this file as the starting point for every export. These are **working targets, not official platform guarantees**: platforms change their requirements and re-encode every upload. Always verify against the platform's current creator documentation before a high-stakes delivery, and record what was verified and when in the handoff.

## Master first, deliveries second
1. Keep a high-quality master: highest resolution available, H.264 High Profile or ProRes/DNxHR when the editor supports it, uncompressed or lightly compressed audio.
2. Derive each platform delivery from the master. Never upscale a delivery encode to make another delivery.
3. Do not stretch footage to fit a ratio. Reframe intentionally (see `references/PRODUCTION_QC.md`, Technical review).

## Delivery table

| Platform / format | Resolution | Aspect | Frame rate | Video codec | Video bitrate | Audio | Loudness target |
|---|---|---|---|---|---|---|---|
| YouTube Shorts | 1080×1920 | 9:16 | 30 fps (60 if shot at 60) | H.264 High Profile | ≈ 8 Mbps at 30 fps; ≈ 12 Mbps at 60 fps | AAC 128–192 kbps, 48 kHz, stereo | −14 LUFS integrated, true peak ≤ −1 dBTP |
| TikTok | 1080×1920 | 9:16 | 30 fps (60 if shot at 60) | H.264 High Profile | ≈ 8 Mbps at 30 fps; ≈ 12 Mbps at 60 fps | AAC 128–192 kbps, 48 kHz, stereo | −16 LUFS integrated, true peak ≤ −1 dBTP |
| Instagram Reels | 1080×1920 | 9:16 | 30 fps | H.264 High Profile | ≈ 8 Mbps at 30 fps; ≈ 12 Mbps at 60 fps | AAC 128–192 kbps, 48 kHz, stereo | −16 LUFS integrated, true peak ≤ −1 dBTP |
| YouTube long-form | 1920×1080 (or 3840×2160 for 4K) | 16:9 | 24 / 30 fps (match source) | H.264 High Profile | 1080p30 ≈ 8 Mbps; 1080p60 ≈ 12 Mbps; 4K30 ≈ 45 Mbps | AAC 128–192 kbps, 48 kHz, stereo | −14 LUFS integrated, true peak ≤ −1 dBTP |

## Duration and file-size notes
- **YouTube Shorts:** up to 3 minutes. Keep the intended runtime in the brief; do not pad to fill it.
- **TikTok:** uploads up to 10 minutes from the app/desktop (limits change; verify). Short-form audience retention still favors tight edits.
- **Instagram Reels:** up to 90 seconds when recorded in-app; longer uploads via the app/desktop (up to 15 minutes) are allowed — verify the current limit per project.
- **YouTube long-form:** no practical duration cap for verified accounts; file size limit is 256 GB or 12 hours, whichever comes first (verify current limits).
- If a delivery exceeds a platform's size limit, lower the video bitrate first (never below ~5 Mbps for 1080p), then consider a shorter cut — do not drop below 1080p for the main delivery.

## Loudness — read this before mastering
- These LUFS numbers are **targets the platforms normalize toward, not requirements they publish**. YouTube's widely used reference is about −14 LUFS; TikTok and Instagram publish no official loudness target at all.
- The −16 LUFS target used here for TikTok and Reels is a conservative, speech-first choice: dialogue-led short video sounds clear and unstrained at −16, and a −14 LUFS master also plays well on short-form feeds. Either is defensible; do not present −16 as an official TikTok/Instagram rule.
- YouTube only turns loud uploads **down**; it never boosts quiet ones. Mastering hotter than the target gains nothing — the excess is cut, and peaks above −1 dBTP can distort after the platform re-encodes to AAC.
- Measure with a real loudness meter (integrated LUFS + true peak, e.g. `ffmpeg -i input.mp4 -af loudnorm=I=-14:TP=-1:LRA=11:print_format=json -f null -`). If no meter is available, say so in the QC report and do not claim the loudness target was met.
- Keep dialogue intelligible above music and effects at all times; loudness targets never justify burying speech.

## Container and naming
- Container: MP4 (`.mp4`) for all four deliveries unless the platform explicitly requests otherwise.
- File names: `project_platform_version.mp4` (for example `camel-100-liters_tiktok_v2.mp4`). Never reuse the same filename for a revised version — some devices and apps cache by URL/name and will keep playing the old file.
- Captions: burn in only when the platform workflow requires it; otherwise deliver a matching `.srt` sidecar per `references/CAPTION_SPEC.md`.

## When a spec is missing or uncertain
- Check the platform's official creator/help documentation first; do not copy numbers from a random blog.
- If verification is unavailable, use the table above, export conservatively, and mark the spec "unverified — used working target" in the handoff.
- Never invent a codec, bitrate, or limit. A stated uncertainty is always better than a confident fabrication.
