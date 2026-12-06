# Audio asset register

Use `ASSET_REGISTER_TEMPLATE.csv` to track provenance and licensing metadata for audio assets considered or used by Muse. This is not a shared/downloadable stock library and does not grant reuse rights. Keep third-party files private and separate from finished exports; never redistribute isolated assets. Re-verify the exact item license and destination before reuse. For generated ElevenLabs SFX/music, follow the restrictions in `references/MUSE_AUDIO_STUDIO.md`; metadata tracking does not authorize compiling outputs into a shared sound library.

Suggested project layout (create only when needed):

```text
project-name/
  audio/
    source/       # private, licensed source assets
    generated/    # project-specific generated assets
    stems/        # dialogue, music, ambience, Foley, SFX
    exports/      # approved final mix
    AUDIO_HANDOFF.md
```
