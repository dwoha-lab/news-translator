# News Translator

A Claude skill that translates Bengali news articles into professional English following the journalistic standards of The Daily Star.

Default source is any Bengali news article from any news site.

## What It Does

- Accepts Bengali news text
- Classifies the story type (accident, crime, political, feature, health, economic, education, etc.)
- Applies the matching newsroom template
- Outputs English copy with a headline, translated body, and a translator's note
- Preserves given terms (upazila, OC, Tk, lakh, crore) by default

## What It Does Not Do

- Does not translate op-eds, editorials, or opinion pieces
- Does not translate literary or conversational Bengali
- Does not translate social media posts
- Does not fabricate facts — if the Bengali is ambiguous, the translator's note flags it

## Installation

1. Clone or download this repository
2. Place the `news-translator` folder inside your Claude skills directory
3. Invoke the skill in Claude by providing a Bengali news URL, pasted Bengali article text, or a translation request

## Usage Step

1. Initiating Skill:

- Invoke the skill
    > /news-translator 
- Paste Bengali text
    > Paste copied Bengali text

2. Paste News and Ask directly:
> Translate this Bengali news report using news-translator skill

## Customization

All user-editable files live in the `config/` folder.

### Extend the glossary

Edit `config/glossary.md`. Add proper nouns, place names, institutions, and designations specific to your region or beat. The glossary is structured by category for easy scanning.

### Output style

Do not edit `config/output-style.md`. If needed to use a different output style, also make sure to change the references as per the requirement.

This can be used to use to toggle between multiple styles added accordingly, or using as hybrid.

## Folder Structure

news-translator/
├── SKILL.md                    Main controller, read first by Claude
├── README.md                   This file
├── LICENSE                     MIT license
├── references/
│   ├── journalistic-rules.md   Core The Daily Star principles
│   ├── story-templates.md      Lead and body structure per story type
│   └── style-guide.md          Numerals, dates, times, attribution, spelling
└── config/
│   ├── glossary.md             Proper nouns, places, institutions
│   ├── output-style.md         Output Style of The Daily Star


## Contributing

Contributions are welcome, especially:

- Glossary entries
- Source profiles for other Bengali news sites
- Bug reports with before-and-after Bengali→English pairs
- Template refinements for story types not yet covered well

Open an issue or submit a pull request.

## License

MIT. See `LICENSE`.

## Acknowledgments

Built on the journalistic conventions of The Daily Star.