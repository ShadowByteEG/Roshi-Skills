# Fact-Check Workflow

Run this **before** production, not during QC. A wrong number, quote, or religious text caught after the voice is recorded costs a full re-record; caught here it costs one search. `references/PRODUCTION_QC.md` treats materially false information as a **Critical** defect — this file is how you prevent it from ever reaching QC.

## The rule
Every verifiable claim in the script must have a source **written down next to it** before the script is approved. A claim without a source is a draft line, not a script line. Never write "studies show", "experts say", or "it is known" without naming the study, expert, or source.

## Step 1 — Numbers
- List every number in the script: quantities, dates, durations, weights, percentages, rankings, prices.
- For each number, record: the number as spoken, the source (named publication, institution, or dataset), the source URL or document, and the date it was checked.
- Round honestly: if the source says "100–150 liters", the script must not say "exactly 150 liters". A range stays a range; an approximation is labeled as one ("about", "up to").
- If two reputable sources disagree, use the range both support, or pick the more authoritative one and note the disagreement in the handoff. Never silently pick the more dramatic number.
- Recheck any number that came from memory. Memory is not a source.

## Step 2 — Quotes and attributions
- Every quote must be checked against its original text. Record the original wording, the speaker/author, and the source.
- A paraphrase must be labeled as a paraphrase — in the script, in the captions, and in the description. Never caption a paraphrase as a direct quote.
- If the original wording cannot be found, cut the quote or rephrase it as a general idea without attribution.

## Step 3 — Names, places, events
- Spell names and place names as the source spells them. Check dates of events against at least one reliable source.
- Do not state a cause ("X happened because of Y") unless the source states that cause.

## Step 4 — Record it
Keep a short fact-check table with the project (in the Project State record or the brief):

| Script line | Claim | Source | Checked (date) | Status |
|---|---|---|---|---|
| "الجمل بيشرب 100 لتر" | Camel drinks ~100 L in 10 min | San Diego Zoo / National Geographic | 2026-12-06 | ✓ verified |

Any claim marked "unverified" blocks the script approval. The user approves the script **with** its sources, not without them.

## Appendix — Religious content (strict)

Applies to any Islamic content: Quran, hadith, seerah, fiqh, or religious history. The standard here is higher than general content: zero mistakes, everything sourced.

### Quran
- Copy every ayah **exactly, with full tashkeel (diacritics)**, from a verified source — Tanzil (tanzil.net) or quran.com. **Never copy an ayah from memory.**
- Record the surah name, surah number, and ayah number next to the verse in the script and in the video description.
- Do not paraphrase an ayah and present it as Quran. A paraphrase is commentary, and must be labeled as such.
- On-screen ayah cards use Amiri (bundled in `fonts/Amiri/`) — the Quranic text font — not the caption font.

### Hadith
- Use sahih or hasan hadith only. Record the collection, book/chapter, hadith number, and grading (e.g. "Sahih al-Bukhari 6340", "Sunan al-Tirmidhi 2396, hasan").
- Show the collection, number, and grading on screen whenever a hadith is quoted.
- If a hadith's authenticity is disputed or weak, do not use it. If in doubt, leave it out and say so.
- Never attribute to the Prophet (ﷺ) words that are actually a scholar's saying, a proverb, or a paraphrase.

### General religious rules
- No depiction of prophets, companions, or angels — in visuals, voice, or text.
- No fatwas (religious rulings). Do not present a contested opinion as settled.
- No sectarian disputes, no invented stories, no "it is said" anecdotes without a source.
- A scholar's opinion is attributed to that scholar by name, with the source. A general reflection is labeled as reflection, not as revelation.
- When a religious claim cannot be verified to this standard, cut it. A shorter honest video beats a longer doubtful one.
