# Style Guide

Mechanical conventions for Bengali→English news translation. Apply these to every output.

## Numerals

- Convert all Bengali numerals to Arabic: ০১২৩৪৫৬৭৮৯ → 0123456789
- Numbers below 10: spelled out (one, two, nine) except ages, times, dates, measurements
- Numbers 10 and above: digits (10, 25, 3,500)
- Exception: a sentence never starts with a digit — spell it out or rewrite
- Retain South Asian number words: lakh (1,00,000), crore (1,00,00,000)
  - Use comma after three decimal points from right, then comma in each two decimal points.
  - "2 lakh" not "2,00,000"
  - "5 crore" not "50 million"

## Dates

- Bengali date format (২৩ এপ্রিল ২০২৬) → "April 23, 2026"
- In body text, use "today," "yesterday," "Thursday," "on Friday" where the source supports it
- If "today", "yesterday" etc used, always provide day of the week in a bracket. 
  - Example: today (Sunday)
  - Cross-reference date from google calendar and also consider the time zone use.
- Full date on first reference when ambiguity is possible
- Bengali day names:
  - রবিবার → Sunday
  - সোমবার → Monday
  - মঙ্গলবার → Tuesday
  - বুধবার → Wednesday
  - বৃহস্পতিবার → Thursday
  - শুক্রবার → Friday
  - শনিবার → Saturday

## Times

- 12-hour format with lowercase am/pm, no space, no periods: "11:45pm"
- Use "around" for approximate times: "around 1:30pm"
- Bengali time phrases:
  - সকাল → morning ("around 8:00am")
  - দুপুর → noon/afternoon ("around 1:00pm")
  - বিকেল → afternoon ("around 4:00pm")
  - সন্ধ্যা → evening ("around 6:30pm")
  - রাত → night ("around 10:00pm")
  - ভোর → dawn ("around 5:00am")
  - দুপুর দেড়টা → around 1:30pm
  - সকাল এগারোটা → 11:00am

## Currency

- Bangladeshi taka: "Tk" before the amount: "Tk 6,01,824"
- Use lakh/crore for amounts ≥ 1 lakh: "Tk 5 lakh," "Tk 2 crore"
- US dollar equivalent only when the amount is central to the story and the source provides context

## Names of Persons

- Format: Full Name, age, of village/area in upazila, district
  - "Azizur Rahman Junel, 35, of Gopshahar in Dakshin Surma upazila in Sylhet"
- Age in digits, comma-separated, no "years old"
- Use the most widely attested English spelling — check `config/glossary.md`
- Name before title for common use: Mohammad Ashraf Uzzaman, officer-in-charge of Kotwali Police Station"
- For special case, use title before name: Commerce Minister Khandaker Abdul Muktadir
- Second reference: last name only, or shortened title ("the OC," "Uzzaman")
- Do not use honorifics (Mr., Ms., Dr.) in news copy unless in a direct quote

## Place Names

- Use standard English transliterations — check `config/glossary.md`
- Common pattern: "[larger]'s [smaller]" — "Sylhet's Dakshin Surma upazila" or "[smaller] in [larger]" - "Dakshin Surma Upazila in Sylhet
- On first reference to a smaller place, anchor it: "Telibazar area in Dakshin Surma upazila of Sylhet"
- On second reference, the smallest unambiguous name suffices

## Local Administrative Terms — Retain As-Is

Do not translate these. They carry meaning that English equivalents lose.

- **Upazila** — sub-district (do not say "sub-district")
- **Union** — lowest rural administrative unit
- **Sadar** — central/main (as in "Sylhet Sadar upazila")
- **Division** — largest administrative unit (Sylhet division)
- **Haor** — large seasonal wetland, specific to northeastern Bangladesh
- **Beel** — smaller wetland or lake
- **Ghat** — landing/dock
- **Bazar** — market

## Official Designations — Retain As-Is

- **OC** — Officer-in-Charge (of a police station)
- **SI** — Sub-Inspector
- **ASP** — Assistant Superintendent of Police
- **SP** — Superintendent of Police
- **DC** — Deputy Commissioner (district administrator)
- **ADM** — Additional District Magistrate
- **UNO** — Upazila Nirbahi Officer
- **DG** — Director General
- **MP** — Member of Parliament

Spell out on first reference, abbreviate thereafter. Example:
- First: "Mohammad Ashraf Uzzaman, officer-in-charge (OC) of Dakshin Surma Police Station said..."
- Second: "the OC said..."

## Attribution Verbs

- **Default:** said
- **For ongoing claims:** said, according to
- **For written statements:** said in a statement, wrote, read
- **For contested claims:** claimed, alleged
- **Avoid:** stated, revealed, informed, opined, disclosed, pointed out, noted (unless specifically apt)

## Bengali Attribution Verbs → English

- বলেন / বললেন → said
- জানিয়েছেন / জানান / জানায় → said
- উল্লেখ করেন → said (not "noted," not "mentioned")
- মন্তব্য করেন → said (not "commented")
- দাবি করেন → claimed (only if contested)
- অভিযোগ করেন → alleged
- স্বীকার করেন → admitted, acknowledged
- অনুযায়ী → according to
- সূত্রে জানা গেছে → according to sources / sources said

## Transition Phrases

- এদিকে → Meanwhile
- তাছাড়া → In addition / Separately (do not use "Besides")
- উল্লেখ্য → often dropped; if essential, fold into prose ("Notably")
- এ বিষয়ে → Regarding this matter / Being asked
- এ প্রসঙ্গে → In this connection / On this

## Spelling

- **Default:** British spelling (Daily Star convention)
  - organised, colour, programme, centre, metre, defence, labour, honour
- Be consistent within a single article

## Punctuation

- No Oxford comma by default
- Use curly quotes (“ ”) not straight (" "), not Bengali chevrons (‘ ')
- Em dash (—) for parenthetical breaks; use sparingly
- Single quotes for quotes within quotes
- Commas inside closing quotation marks is acceptable


## Headlines

- Sentence case, not title case (Daily Star convention)
- Present tense for past events ("Father killed as lorry hits motorcycle")
- No period at the end
- Numbers as digits even if below 10 ("3 youths killed")
- Avoid articles (a, an, the) when they can be cut without loss

## What to Drop from the Bengali Source

- Emotive flourishes unless in direct quotes ("মর্মান্তিক," "হৃদয়বিদারক," "চাঞ্চল্যকর")
- Moral framing at the end of stories ("পরিবার শোকে স্তব্ধ")
- Rhetorical questions posed by the reporter
- Repetition of facts already stated
- Padding phrases ("জানা যায়," "বলা বাহুল্য") — translate the substance, not the filler

## What to Preserve

- Every fact stated in the source
- Every named person, place, institution
- The sequence of events
- All quotes, rendered verbatim in English
- Numbers and measurements
- Direct attributions