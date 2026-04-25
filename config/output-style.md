# Output Style

## Mode: daily-star

Output matches The Daily Star's Bangladesh-English idiom. Suitable for readers familiar with Bangladesh who want news that feels local.

- **Spelling:** British (organised, colour, programme, centre)
- **Currency:** Tk with South Asian units — "Tk 5 lakh," "Tk 2 crore"
- **Numbers:** lakh and crore retained, use decimal separator as 1,00,00,000
- **Local terms:** upazila, union, haor, OC, UNO, DC retained without gloss
- **Headline case:** sentence case, verb forward
- **Punctuation:** no Oxford comma
- **Geographic framing:** minimal — assumes the reader knows Bangladesh
- **Time format:** "around 11:45pm" (no space, no periods)
---

### Translator's Note

**Include:** `yes`

Valid: `yes` | `no`

When `yes`, every translation ends with a short translator's note flagging transliterations, neutralized framing, or interpretive choices. When `no`, the note is omitted — use only when the output is going straight to a copy desk that will review anyway.

### Bengali Source Terms in Parentheses

**Include:** `no`

Valid: `yes` | `no`

When `yes`, the original Bengali term appears in parentheses after the first use of a proper noun: "Murari Chand College (মুরারিচাঁদ কলেজ)." Useful for academic or bilingual readers. Off by default — clutters news copy.

### Currency Conversion

**Include:** `no`

Valid: `yes` | `no` | `auto`

- `yes` — always add USD equivalent
- `no` — never
- `auto` — follow the Mode default

### Local Term Glossing

**Include:** `auto`

Valid: `yes` | `no` | `auto`

- `yes` — always gloss upazila, haor, etc. on first reference
- `no` — never gloss
- `auto` — follow the Mode default

---

### Output

  **File Format:** docx

  **Output Directory:** `C:\Users\dwoha\Documents`

  **Filename convention:** `{slug}-{dd}{mon}{yyyy}.docx`
  Example: `measles-sylhet-25apr2026.docx`