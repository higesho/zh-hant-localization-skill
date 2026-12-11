# zh-hant-localization — Traditional Chinese game localization patch skill

> A combined edition that covers all 13 languages, with any of them as the source or the target, is at [game-localization-skill](https://github.com/higesho/game-localization-skill). Overview of all editions: https://higesho.github.io/ja/skills/

A guide for building Traditional Chinese (繁體中文) translation patches for English PC games, written as a Claude skill (`SKILL.md` plus reference files). It targets Taiwan (zh-TW) first and notes where Hong Kong (zh-HK) differs.

It is derived from [jp-localization-skill](https://github.com/higesho/jp-localization-skill), which collects the techniques, decisions and pitfalls from localizing about 100 English PC games into Japanese, from DOS/DOSBox titles to native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Japanese and Chinese share the hard engineering problems (double-byte encodings, thousands of glyphs, no spaces between words), so the engine-level parts (finding text, injection, glyph supply, test harnesses, release checks) carry over almost unchanged. The language-specific parts have been rewritten for Traditional Chinese: Big5/CP950 trail-byte collisions and custom double-byte codes, free Traditional Chinese fonts and glyph standards, 避頭尾 line breaking, Taiwanese punctuation, Taiwan vs mainland vocabulary, register and per-character speech style, measure words in runtime-assembled text.

*一份以英文撰寫、附繁體中文範例的指南，說明如何為英文 PC 遊戲製作繁體中文化補丁（以臺灣用語為主，並註明香港用法的差異）。*

## Contents

| File | What it covers |
|---|---|
| `zh-hant-localization/SKILL.md` | Rules and the overall workflow |
| `references/investigation.md` | Identifying executable formats and engines, finding text and fonts, DOSBox build differences, SteamStub, editions, copy protection |
| `references/injection.md` | Injection methods in order of preference, choosing a proxy DLL, string relocation, rebuilding resources, engine-specific runtime hooks, movie subtitles |
| `references/encoding-fonts.md` | Big5/CP950 and custom double-byte codes, what the game's own text code breaks, glyph supply and free fonts, advance widths, 避頭尾 line breaking, text length, numbers |
| `references/translation.md` | Extract → parallel LLM translation → merge → normalization pipeline, zh-TW vs zh-HK, why not to convert from Simplified, register and speech style, measure words and word order in assembled text, strings that must not be translated, LLM pitfalls, check scripts, transcription |
| `references/review.md` | Bilingual review after translation: line-by-line comparison, character sheets and glossary errors, simplified-character and mainland-term lints, what not to apply |
| `references/zh-hant-notes.md` | Sourced facts: Big5/CP950/HKSCS, MOE punctuation, line-breaking rules, CLDR formats, subtitle norms, platform and game terms, fonts and licences |
| `references/testing.md` | Background input injection, screen capture, drawn-text logs and automatic comparison, common traps, cleanup |
| `references/release.md` | Pre-release checklist, package contents, handling bug reports, recurrence-prevention table |
| `references/title-index.md` | Index of cases by engine and technique |

(`references/` means `zh-hant-localization/references/`.)

## Usage

- **Claude Code**: put the `zh-hant-localization` folder in `~/.claude/skills/` or in a project's `.claude/skills/`. Claude loads it for requests such as "translate this game into Traditional Chinese" or 「把這個遊戲中文化」.
- **Claude apps (claude.ai etc.)**: zip the `zh-hant-localization` folder and add it with the skill upload feature.
- It also works as a plain manual for people.

## Notes

- The cases cited in the references come from Japanese localization work. The engine techniques transfer, but always verify on the actual game and edition.
- The language guidance follows how Traditional Chinese is actually written in Taiwan (and Hong Kong where noted): games, platform UIs, books, Ministry of Education dictionaries and standards. Corporate style guides are cited as one source among others.
- Respect each game's EULA and copyright when making and distributing patches. Do not ship the original program or data, and use only fonts whose licence allows it. Be especially careful with games that have online features.
- Respect the licences of existing community translations; use them for reference only unless you have permission.
- Script and folder names (`extract.py`, `win.py`, `_zh/` etc.) are working names from the original projects. This repository contains no tools.

## License

[CC0 1.0 Universal](LICENSE): free to use, modify and redistribute.
