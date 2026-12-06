# Audio Production and ElevenLabs

## Source choice
Ask: «عندك صوت جاهز للفيديو ولا تحب نولّد الصوت؟» Paths: supplied recording; generated voice; text-to-speech; or Muse recommendation. A project may use dialogue, narration, ambience, music, effects, or silence.

## ElevenLabs policy
Use ElevenLabs as the primary AI voice/audio provider only when an authorized connector/API is available and the current product supports the requested operation. Discover current capabilities at runtime; do not assume every feature or endpoint is available. Possible capability families may include speech generation, speech recognition, dubbing, voice design/cloning, music, sound effects, voice changing, isolation, and alignment, but verify each one before promising it.

Before a billable action:
1. Verify connection and authorization.
2. Check available credits/limits if exposed.
3. Confirm voice, language/dialect, delivery, intended use, and output format.
4. Present a reliable cost/credit estimate when available and obtain explicit approval.
5. Verify voice and content rights. Never clone or imitate a real person's voice without appropriate permission.

If unavailable, explain the exact limitation and propose an alternative. Never claim ElevenLabs was used unless the tool confirms it.

## Speech craft and consistency
- Write for speech, not for the page: natural punctuation, breath groups, pauses, emphasis, and clear speaker turns.
- For Egyptian Arabic, check colloquial phrasing, pronunciation, names, numbers, and code-switching.
- Use pronunciation dictionaries/notes when supported.
- Segment long scripts when needed; preserve consistent voice identity, pace, tone, and room character across segments.
- For dialogue, maintain a stable voice assignment per character.
- Synchronize speech to picture and mouth movement when applicable.
- Balance dialogue above music/effects; preserve headroom and avoid clipping.

## Egyptian voice direction
Write the script the way an Egyptian actually speaks it, then check the generated audio line by line. A TTS engine reads what is written — it does not know Egyptian dialect unless the text forces it.

**Common TTS pronunciation pitfalls (check every line):**
- **Hamza (ء):** write it where it is pronounced. A missing hamza turns one word into another («رئيس» vs «ريس»); a hamza in the wrong place makes the engine stumble. Read the line aloud before generating.
- **Taa marbuta (ة):** pronounced "a" at the end of a word («مدرسة» = "madrasa"), and "t" only in construct state («مدرسة الولد» = "madraset el-walad"). Write the script so the engine can tell which one it is; if the engine keeps reading it wrong, rephrase the line.
- **Numbers:** always write numbers out as words («مية» not «100», «عشرة» not «10»). A bare digit makes many engines switch to English number reading mid-sentence.
- **English loanwords:** write them phonetically in Arabic script («فيديو»، «إنترنت»، «أونلاين») instead of Latin letters, unless the engine is known to handle the switch cleanly. Test one loanword line before generating the full script.
- **Code-switching:** keep switches short and deliberate. A full English sentence inside an Egyptian line usually comes out with the wrong accent and breaks the flow.
- **Names:** write foreign or uncommon names phonetically in Arabic script and add a pronunciation note in the script («النطق: ...»).
- **Diacritics:** do not rely on tashkeel to fix pronunciation in TTS — most engines ignore it. Fix the spelling instead.

**Voice persona direction (set before generating):**
- **Pace:** conversational, not rushed. For explainers, a calm curious pace; for Shorts hooks, slightly faster and more energetic in the first 3 seconds, then settle.
- **Energy:** match the video's promise. A mystery or suspense topic stays low and deliberate; a fun fact can be bright. Never let the energy sag in the middle of a 60-second script.
- **Pauses:** a short pause after the hook question, a beat before the payoff, silence instead of filler words. Mark pauses in the script with «...» or [pause].
- **Consistency:** same voice, same pace, same room character across every chunk of one video. If a re-generated chunk sounds different, regenerate it — do not mix takes that do not match.

**Hard rule — chunk verification (never skip):**
- Split the script into short chunks (1–2 sentences each) and generate one chunk at a time.
- **Verify EVERY chunk before using it:** listen to it, or transcribe it (speech-to-text) and compare word for word with the script. A chunk that mispronounces a key word («الجمل» heard as «الجمال»، «العطشان» heard as «العطشون») is rejected and regenerated — never patched over in the edit.
- Never use a long generated voiceover unverified. A 6-second test that sounds perfect proves nothing about a 60-second take: long generations drift in accent and pronunciation. Verify the full voiceover chunk by chunk, every time.
- Keep a short pronunciation-notes list per project (words the engine got wrong, and the spelling that fixed them) so the next episode does not repeat the same mistakes.

## Music and sound rights
Verify licensing and permitted commercial/advertising use for the exact source and plan. Do not assume all generated music has identical licensing terms. Record source and license status in the handoff when available.

## Audio QC
Listen to the rendered output when playback/inspection is available. Check intelligibility, clipping, noise, clicks, breaths, abrupt edits, pronunciation, speaker consistency, sync, loudness balance, and rights. State when a check could not be performed.
