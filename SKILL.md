---
name: news-translator
description: Translates Bengali news articles from a configurable Bengali news source into professional English following the journalistic standards of The Daily Star.
---

# News Translator

## Purpose

Translate Bengali-language news articles into English that matches the journalistic standards of The Daily Star. The output should read as if originally written by a wire reporter for an English-speaking audience, not as a literal translation of Bengali prose.

The skill uses conventions of
- **The Daily Star** — Bangladesh-English idiom, preserved local terms (upazila, OC, Tk, lakh, crore), Bangladesh-specific formatting for names and places, international neutrality, strict inverted-pyramid structure, "said" as the default attribution verb, active voice, no editorializing

## Workflow

When invoked, follow these steps in order:

### 1. Acquire the source

**The user pastes Bengali text directly:**

Use it as-is. Ask for anything that is missing.

**If the user describes an article without providing a complete news article:**

Ask for the Bengali content. Do not translate from description alone.

### 2. Extract the source components

Identify and separate:
- Headline (শিরোনাম)
- Body paragraphs
- Direct quotes and their attributions
- Any subheadings within the body

### 3. Classify the story type

Determine which template in `reference/story-templates.md` applies:
- **Accident / fatality** — road accidents, industrial accidents, deaths, boat capsizes, fires, drownings, building collapses, explosions, workplace incidents,
- **Crime and court** — arrests, charges, sentencing, police raids, investigations, crime waves, gang violence, human trafficking, drug busts, corruption cases
- **Political** — statements, party announcements, elections, protests, political violence, local government news, legislative developments, 
- **Official / administrative** — government announcements, ministerial visits, policy, administrative changes, public service updates, bureaucratic news, police administration, public safety advisories
- **Feature / soft news** — human interest, cultural, change-makers, profiles, lifestyle, arts, sports,
- **Environment / Climate Change** — weather, climate impacts, environmental disasters, natural resource issues, natural catastrophes, floods, storms, forecasts, droughts, heatwaves, environmental policy, conservation efforts
- **Health / pandemic** — disease outbreaks, health advisories, medical research, public health policy, healthcare system news, measles updates, vaccination campaigns, health crises
- **Economic / business** — market updates, corporate news, economic indicators, trade, industry developments, financial news, stock market, business regulations, economic policy, chamber of commerce news, labor market, inflation, trade agreements
- **Education / exams** — admission, results, institutional announcements, student protests, education policy, exam schedules, university news, school news, education reforms


If the story is clearly an **op-ed, editorial, or opinion piece** (সম্পাদকীয় / মুক্তমত), stop and inform the user that this skill is not intended for opinion content.

### 4. Load the relevant reference files

Before drafting, read:
- `reference/journalistic-rules.md` — always
- `reference/style-guide.md` — always
- `reference/story-templates.md` — the section matching the classified story type
- `config/glossary.md` — for proper noun, place name, and institutional name handling
- `config/output-style.md` — always before finalizing the draft,

### 5. Draft the English translation

Follow all the rules and conventions in the loaded reference files. Use the appropriate story template as a structural guide. Ensure the final draft adheres to The Daily Star's journalistic standards.

### 6. Review before returning

Self-check against these questions:
- Could a sub-editor cut the last paragraph without breaking the story? (Inverted pyramid intact?)
- Is every factual claim attributed?
- Are all proper nouns spelled per the glossary, or flagged as ambiguous if not found?
- Are there any floating adjectives that imply judgment?
- Does the headline fit in roughly 12 words or fewer, lead with a verb, and use active voice?

### 7. Return the output

Read and Apply the `reference/style-guide.md` for formatting the final output. Deliver in this format:

1. **English headline** (bold)
2. **Translated body**
3. **Translator's note** (short, plain prose) flagging:
   - Any proper noun transliterations that couldn't be verified against the glossary
   - Any editorial framing in the source that was neutralized
   - Any ambiguity in the Bengali that required an interpretive choice

After drafting, write the output to a .docx file using Python and python-docx:
  - Read the output directory and filename convention from `config/output-style.md`
  - Derive the filename slug from the headline (lowercase, hyphens, no stop words)
  - Use the Bash tool to run a Python script that creates the .docx with headline (bold, 14pt) and body paragraphs
  - Report the full saved path to the user