---
name: zh-hant-localization
description: Step-by-step guide for building Traditional Chinese (繁體中文) translation patches for English PC games, primarily for Taiwan (zh-TW) with notes for Hong Kong (zh-HK). Targets DOS/DOSBox games, native Windows games and newer engines (Unity, Unreal, Infinity Engine EE, Electron and others). Covers engine identification and choosing an injection method, Big5/CP950 pitfalls and custom double-byte codes, glyph supply for thousands of hanzi with free fonts, 避頭尾 line breaking, Taiwan vs mainland vocabulary, register and per-character speech style, LLM-assisted parallel translation with glossaries, bilingual review, test harnesses, pre-release checks and player bug reports. Use for requests such as "translate this game into Traditional Chinese", "make a zh-TW patch", "Taiwanese Chinese patch", "繁體中文化", "中文化補丁", "漢化", "遊戲中文化", or "fix the Chinese patch".
---

# Traditional Chinese Game Localization Patch Skill

A guide for turning English PC games into Traditional Chinese with a patch. It was derived from a skill written after localizing about 250 games into Japanese. Japanese and Chinese share the hard engineering problems (double-byte encodings, thousands of glyphs, no spaces between words), so the techniques for finding text, injecting it, drawing it, testing and releasing carry over almost unchanged; encoding details, fonts, punctuation and language rules were rewritten for Traditional Chinese. Game titles in parentheses name the game where a technique or lesson came from; use them as leads when you meet a similar engine.

## Rules

1. **Never overwrite the game's files.** Removing the patch DLL or data must bring back the English game. Keep the translation outside the DLL where possible, as UTF-8 text the players can edit. If the game already has an override mechanism that needs no DLL, use it first.
2. **Never ship the original program or data.** Ship images as diffs (XOR etc.) restored at run time, or generate them at run time.
3. **Draw distributed glyphs and images only with freely licensed fonts** (SIL OFL and similar): Noto Sans/Serif CJK TC, Source Han Sans/Serif TC, LXGW WenKai TC, Cubic 11, Fusion Pixel Font, jf open 粉圓, GNU Unifont. Include the licence text and credit it in the readme. Do not use commercial fonts bundled with the OS or office software (Microsoft JhengHei, MingLiU, DFKai-SB…).
4. **Do not translate strings the game compares or parses**: command words, keywords, resource IDs, strings used to build file names, save-folder names, cheat codes. Translate them only at draw time (references/translation.md, "Strings the game compares").
5. **Every menu item keeps a working hotkey.** A Chinese label has no letter, so show the original key next to it (離開(Q), "[Q] 離開"), unique within each menu. Before release, press every key of every menu in the real game, and finish character creation.
6. **Never print riddle answers outright.** Offer multiple choice with plausible decoys plus "type it yourself" (in English, since old games cannot receive IME input). Manual-lookup copy protection is the opposite: showing the answer is fine. If the shipped build already accepts any answer, nothing is needed; check the comparison first.
7. **Pick the encoding deliberately.** Big5/CP950 trail bytes include ASCII 0x40–0x7E (backslash in 許 功 蓋, letters, ^ ~ { | }), so they collide with control symbols, escapes and case conversion. Unless the game is already Big5, use a custom double-byte code with both bytes ≥ 0xA1, frozen in codes.json, or UTF-8/UTF-16 where the engine supports it.
8. **Translate from English into Taiwanese Traditional Chinese.** Never produce the text by converting a Simplified translation (OpenCC or similar): character conversion does not fix vocabulary, grammar, transliteration or register. State the variant (zh-TW, or zh-HK if built separately) in the readme.
9. **Do not disturb the person using the PC.** During tests do not bring the game to the foreground, move the real mouse or go fullscreen. Inject input in the background and capture the screen without taking focus (references/testing.md). If foreground input is unavoidable, ask first.
10. **Keep test code out of release builds.** Guard it with `#ifdef <PREFIX>_TEST` and build it only with `build.bat test`. Give every PE you ship a VERSIONINFO resource (author, project URL, language 0x0404 for zh-TW, 0x0C04 for zh-HK). Test code and missing VERSIONINFO invite antivirus false positives.
11. **A proxy DLL forwards every export of the real system DLL** (winmm has 192). Generate the list from the real DLL; never hand-pick. A partial list breaks other system DLLs that import from it on users' machines.
12. **Write scripts containing backslashes with a file-writing tool**, not a shell heredoc, which mangles `\\`, `\n` and `\1`. Keep Windows batch files in CRLF.
13. **Ask before downloading** fonts, mods, packages or any other external files.
14. **For games with online features, read the EULA first** (translation, modification, mods, server communication) and make sure data sent to servers stays identical to the English game.
15. **Write the Chinese the target culture actually uses.** Taiwanese players get Taiwanese vocabulary (軟體, 滑鼠, 儲存, 影片, 網路), Taiwanese punctuation (「」『』, full-width marks) and the address forms of the setting: 你 toward the player as in Taiwanese games, 您 where the speaker is polite, classical or 武俠 speech where the character calls for it. Each character keeps the gender and kind the original gives them (他/她/牠/祂; 你/妳 by the style sheet), and player-gender lines get one string per gender. Do not flatten text into neutral wording or adopt inclusive-language forms as a default. Corporate style guides (Microsoft, Netflix) are one source among others; where they differ from real usage, real usage wins.

## Workflow

```
0 Triage → 1 Investigation → 2 Injection method → 3 Encoding, fonts, line breaking
 → 4 Extract, translate, merge → 4b Bilingual review → 5 Testing
 → 6 Pre-release checks → 7 Bug reports
```

Details live in references/. Read only what the current stage needs.

| Stage | Read |
|---|---|
| 0–1 Investigation, versions, engine identification | [references/investigation.md](references/investigation.md) |
| 2 Injection methods | [references/injection.md](references/injection.md) |
| 3 Encoding, fonts, glyphs, 避頭尾 line breaking | [references/encoding-fonts.md](references/encoding-fonts.md) |
| 4 Translation pipeline, variants, register, assembled text | [references/translation.md](references/translation.md) |
| 4b Bilingual review (meaning, speech-style sheet, glossary) | [references/review.md](references/review.md) |
| Sourced facts: Big5/CP950, punctuation, UI and game terms, CLDR formats, subtitles, fonts | [references/zh-hant-notes.md](references/zh-hant-notes.md) |
| 5 Test harness | [references/testing.md](references/testing.md) |
| 6–7 Pre-release checklist, bug reports | [references/release.md](references/release.md) |
| Find cases by engine | [references/title-index.md](references/title-index.md) |

### 0. Triage
- Identify the editions: Steam, GOG, Epic, classic vs. remaster, fan patches and mods.
- Look up the same engine or sister titles in [references/title-index.md](references/title-index.md). Translations of sister titles can be reused by exact English match.
- Check for an official Traditional Chinese release (other platforms, Asian retail editions) and for community translations. Use them for terminology only, and respect their licences.
- For games with online features, read the EULA (rule 14).

### 1. Investigation
- Create a work folder inside the game folder (e.g. `_zh\`) with `src/ tools/ text/ work/ build/ capture/ orig/ test/`. Keep findings in a notes file, one section per edition.
- Identify the executable format: for DOS, Watcom LE, Borland, EXEPACK, Turbo Pascal; for Windows, 32/64-bit, ASLR, SteamStub, RTTI. Identify the engine.
- Find the text storage format and the fonts. Identify the whole set of drawing functions (draw, width, wrap, line break).
- Text rarely lives in one place. Check exe strings, data files, save data, maps, scripts and text baked into images.

### 2–3. Choosing the approach
1. Consider injection methods in this order:
   1. Override without a DLL
   2. File redirection through a proxy DLL
   3. Replacement at load time
   4. Replacement at draw time (hash of the English string → translation)
2. Choose the encoding (rule 7) and a glyph source sized for the game's line height (12 px or more for readable hanzi; DOSBox overlay for 8 px fonts).
3. Plan line breaking: per-character breaks with 避頭尾 rules, or zero-width break spaces for engines that wrap only at spaces.

### 4. Translation
1. extract (with per-string limits in characters and bytes)
2. chunk (dialogue order, with speakers)
3. Translate in parallel with LLM subagents, attaching the glossary and the style sheet. Decide proper nouns and the character sheet (gender, address form, self-reference, speech style) first with a stronger model; translate the body with a lighter model. Key characters by "file + name".
4. check_chunk (placeholders, tags, length, leftover English, simplified characters, mainland terms, half-width punctuation)
5. merge (priority: fixes.json, then automatic fixes, then out/)
6. postfix (term unification)
7. make_data / make_font
8. build
9. **Bilingual review**: compare against the source line by line and re-check the character sheet, glossary and meaning ([references/review.md](references/review.md)). Do not release on format checks alone.

Share one glossary across a series.

### 5. Testing
- **Acceptance evidence**: 0 untranslated strings, 0 format-check errors, 0 mismatches between the drawn-text log and the translation, 100% of the lines read in the bilingual review, and source/target pictures of the main screens side by side. For anything left over, write the count and the reason.
- Test builds get a unique window title, input through shared memory, and a drawn-text log (drawn.txt).
- Capture the screen from the back buffer or the SDL surface.
- Read drawn text at full size and compare it with the translation: look for tofu boxes, garbled trail bytes, wrong glyph forms, punctuation at line starts, truncation and overflow.
- After testing, restore cfg files, saves, registry entries, placed DLLs and steam_appid.txt.

### 6. Pre-release checks
- Complete the checklist in [references/release.md](references/release.md). Distribution and hosting are out of scope.

### 7. Bug reports
- Try to reproduce first. Even without a reproduction, fix it if the cause is plausible. Suspect differences in the reporter's setup (edition, mods, settings, non-ASCII paths, DLC, system code page 950 vs other).
- After a fix, look for the same cause elsewhere: other patches using the same engine or encoding, and every instance of the same code pattern.
- Add lessons that generalize to the references of this skill.
