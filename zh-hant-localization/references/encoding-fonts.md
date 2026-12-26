# Encodings, fonts, glyphs, and line breaking

> The game titles cited in parentheses come from earlier Japanese localization work. Japanese and Traditional Chinese share the hard problems (double-byte codes, thousands of glyphs, no spaces between words), so most techniques carry over directly. Sources for the Chinese-specific facts: [zh-hant-notes.md](zh-hant-notes.md).

## Character set to support
- **Collect the set from the whole translation**, including strings that live in the exe. A typical game needs a few thousand distinct hanzi; count yours. A character missing from the set shows up as a blank or garbage (LEGO SW was missing one character).
- **Plan for:** hanzi, full-width punctuation ，。、；：？！「」『』《》〈〉（）, …… or …, ── (or ——), full-width ～, ×, the 間隔號 dot, plus ASCII digits and Latin letters for names, numbers and abbreviations (HP, MP, XP).
- **Glyph forms:** Taiwan follows the MOE standard forms (常用國字標準字體), Hong Kong its own reference forms. Pick a font subset that matches the target (Noto Sans CJK TC vs HK). Do not draw Japanese or mainland forms of shared code points: Japanese fonts (Misaki, Shinonome, k8x12, BIZ UD) give Japanese shapes and lack many Traditional characters.
- **Characters outside Big5/CP950** are common in real text: name characters 堃 喆, variants 峯 綫 着 脚, Cantonese 嘅 啲 咗 嚟 嘢, symbols ™ © ® ½. If the pipeline uses CP950, fail the build on any such character and either replace it with a CP950 form or change the encoding.

## Choosing an encoding
- **Big5 trail bytes collide with ASCII.** Trail bytes run 0x40–0x7E and 0xA1–0xFE, so the second byte of a hanzi can be `@ A–Z [ \ ] ^ _` a–z `{ | } ~`. 88 CP950 characters end in 0x5C (許 功 蓋 餐 淚 閱 擺 …), which C string literals, path code and script escapes treat as backslash. Trail bytes a–z are changed by toupper/tolower. Control symbols such as ^ (hotkey marker), @, ~, { } are hit by ordinary words.
- **Default: a custom double-byte code with both bytes ≥ 0xA1** (94×94 = 8,836 slots), assigned from the collected character set and frozen in codes.json. It behaves like the EUC-JP the Japanese patches used: nothing collides with ASCII control symbols (Dungeon Lords, HoMM3, Arcanum, IVAN, fheroes2, LoL). EUC-TW (CNS 11643) has both bytes ≥ 0xA1 for its first plane, but its second plane needs 4 bytes; a custom table is simpler.
- **If the game is already Big5/CP950** (Taiwanese or Hong Kong releases, an existing official Chinese edition), keep it and audit every place that inspects single bytes (next section). Engines that use UTF-16 or UTF-8 are used as-is (FoT, Enforcer, SpellForce).
- **Custom codes built around a game's constraints** (from Japanese work; the byte logic is the same):
  - lead 0x80-0xBF / trail 0xC0-0xFE (Al-Qadim, HoMM2). Exclude control codes and special glyphs.
  - lead 0x80-0x9F / trail 0xA0-0xFF, excluding 0xE1 (UFO).
  - lead 0x01-0x1F / trail 0x21-0x7F (DragonStrike). Stronghold used lead 0x02-0x1F minus 09/0a/0d/1a/1b.
  - Single-byte dynamic codes 0x80-0xFF with a 128-entry LRU, writing glyphs into the slots (Gold Box, Krynn). Strings reused later must be reassigned right before drawing and their LRU stamps refreshed (Dark Sun 1).
  - Only the most frequent characters single-byte (MM2: 87, Stronghold: 128), or a ring that assigns only the characters on screen (Wasteland: 96 slots). Chinese text has more distinct characters per screen than kana-heavy Japanese; measure the peak before choosing a ring size.
  - 7-bit data: lowercase a-z as lead bytes and no lowercase in the translation (WotL). ASCII only: self-synchronizing 6-bit symbols (UA).
  - Avoid towupper in a Unicode engine by mapping into a CJK block or the PUA (SpellForce; Grimoire, Darkest Hour's F0xx).
- **Pin glyph codes in a file (codes.json).** If codes change on rebuild, names stored in saves turn into garbage (BaA, Apocalypse).

## Places where the game's own text handling breaks things (search for all of them)
- **Uppercasing:** toupper, CharUpperBuff, `add/sub 0x20`. In Big5 this rewrites trail bytes a–z; in custom codes it corrupts lead bytes (HoMM1/2, Darkest Hour, ToEE, Apocalypse, Dungeon Lords). NOP every site.
- **Backslash and other ASCII trail bytes (Big5 only):** strchr/strrchr for `\` or `/`, escape processing (`\n` in scripts), `|` or `^` as separators, `{` `}` as tag brackets, `@` and `~` as markers. A lead-byte-aware scan, or a code with no low trail bytes, fixes it.
- **Signed reads:** `movsx`, signed isalnum, `cbw` make 0x80+ negative. Change to movzx or route every site through a callback (Menzoberranzan: 11 sites, HoMM4, Krynn).
- **CP_ACP in MultiByteToWideChar** and A-family APIs depend on the player's system code page: right on a Taiwanese Windows (950), wrong elsewhere. Pass the code page explicitly (Divine Divinity, ToEE).
- **wcstombs under the C locale:** text becomes empty or "(null)" (FoT, SpellForce).
- **Control codes:** 0x1F discarded the next byte (MOO2); writing 0xFF as `{c0}` wiped NPC action codes (Ultima V); `%` is a format string (UA); `^` is the hotkey marker (Spelljammer, UA).
- **Collisions with symbols:** rune codes decoded as lead bytes (Ultima V); a frame tile mistaken for ■ (Ultima II).
- **Characters missing from the encoding:** full-width minus was missing from EUC-JP (HoMM3); check Big5 for ™ © ® and name characters.
- **Shadow passes:** keep the lead-byte state past the trail byte when the engine draws the text several times (MOO2).
- **Byte slicing:** `%s-%c`, class[0]+'/', the first 3-4 bytes of a name, `%c%c%c%c`, strncpy. Force the first character single-byte and pad, with build-time asserts (MM2, MM3, Stronghold's FORCE1).

## Supplying glyphs
- **DOS standard:** skip the lead byte; on the trail byte write the glyph into a one-character slot (0x7F/0xFF etc.) and let the game draw it (Al-Qadim, Collection 3, Krynn). Or the DLL draws the glyph and makes the game skip it (Spelljammer, HoMM2, UFO).
- **A fake one-glyph font, or a Mode X sprite** (Collection 3).
- **Build glyphs in the game's own glyph format** and its renderer adds color and shadow (HoMM4, Divine Divinity's shadow font). For text color, draw an "H" once and read back the pixels (Interceptor).
- **Atlases:** add glyphs per texture and recompute UVs (SpellForce); enlarge the page (Dragonshard), merge pages at runtime (Enforcer), composite into an existing font (Elite). Enlarging the font file overflowed a buffer: swap the font in the setup function; fill unused cells with space records (Demon Stone). GL: cache per context, texture names from 0x7f000000, regenerate on width change (KOTOR). Several thousand hanzi rarely fit one texture: generate glyphs on demand (fheroes2) or page them.
- **Runtime OS fonts:** TMP CreateFontAsset (W3), CreateDynamicFontFromOSFont (Fallout Shelter). Check that the chosen OS font has Traditional forms.
- **Fill gaps from a second OFL font** (add_missing): one font lacked a character and it was filled from another (Arcanum, HoMM4). For Chinese, check the primary font against the collected set and fill from Noto CJK TC or Unifont.
- **Missing glyphs can make the game fall back to English** (Grimoire). Test every font size.

## Fonts (free licences only; check each repository's licence file)
- **8 px:** Fusion Pixel Font 8 px, zh_hant / zh_tw variant (OFL). Hanzi at 8 px are barely legible; prefer 10–12 px or the overlay below. Compress for small fields (Fantasy Empires' squash.py).
- **10–12 px:** Fusion Pixel 10/12 px, Cubic 11 俐方體11號 (OFL; MOE common characters plus Big5 level 1). Tall 320x400 modes need a 12–16 px font (Ravenloft used a Japanese 8x12 font; take a Chinese one).
- **16 px:** GNU Unifont (OFL/GPL dual).
- **High-resolution atlases and images:** Noto Sans/Serif CJK TC (HK for Hong Kong), Source Han Sans/Serif TC, LXGW WenKai TC (handwritten style; inherited forms, not MOE forms), jf open 粉圓 (rounded).
- **Choosing a size:** pick typeface and size from the line height; add padding around punctuation (Hexplore, HoMM3).

## High-resolution overlay (DOSBox)
- Have the game draw at 8px and record glyph positions; in GFX_EndUpdate / RENDER_EndUpdate overdraw 12/14/16px glyphs onto the scaled output (Drakkhen, Arena, MOO1). Chinese needs this more often than kana text: complex hanzi need 12 px or more.
- Support every scaler and aspect correction; take the row mapping from Scaler_Aspect (Drakkhen). Read scalerSourceCache; reading output VRAM dropped to 16 fps (MOO1). Screens that reuse buffers: search the screen every frame (Arena's QScan). Judge stroke weight on an enlarged image.

## Advance widths
- **Hanzi and full-width punctuation are full-width; ASCII stays half-width.** EE engines advance by ink width, so fixed-pitch full-width fonts leave gaps; use a proportional version (IWDEE).
- **LEGO ft2 adds letter spacing:** set advance to the ink width. **Scaleform places the baseline at hhea ascent:** adjust asc/desc or descenders clip (HoMM6).
- **Trail bytes get zero width** (or are not counted); lead bytes return width 0. With only inline widths, make bytes 0x80+ measure as half a full-width character (HoMM1's sprite 5Fh).

## Line breaking (避頭尾)
- **Games that break only at spaces:** insert separator spaces between hanzi and draw them with zero width; the game's wrap then works (Spelljammer, UFO, Interceptor, Enforcer, Eschalon 2). Zero width only when the next character is also CJK (UFO); none after ASCII; suppress with U+2060 (BTTF); Godot: U+200B (BaA); 0x1F as the break space (Menzoberranzan).
- **When replacing wrap itself:** any boundary between two hanzi may break. Do not start a line with 、，。：；！？ 」』）》〉 or the 間隔號; do not end a line with 「『（《〈; never split ── or ……, a Latin word, or a number from its % or unit. Do not leave one lone character on the last line (Krynn, HoMM2, fheroes2, SpellForce 2, Demon Stone). Taiwan print does not hang punctuation in horizontal text: push the previous character down with it, or let one mark overhang only if the box has padding.
- **Two wrap functions:** treat the measuring one too, or the last line is cut (Al-Qadim). **Line height changes:** fix downstream layout (EoB1).
- **EE engines:** half-width space + line break + long CJK text dropped sentences; use a full-width space or U+00A0 (BGEE, IWDEE).
- **`\r\n` stops auto-wrap** (LEGO). **NGUI WrapText:** replace it and insert '\n' for keepCharCount (Fallout Shelter).
- **Overflow:** shrink the em until it fits and clip to the window (Arcanum).
- **String concatenation:** "%s %s %s" names: remove the spaces or reorder (Beyond Divinity, Divine Divinity, SpellForce 2). Chinese puts modifiers first: Sword of Fire → 火焰之劍, Merlin's Staff → 梅林的法杖.
- **Vertical text** is not needed for game UI.

## Text length
- Chinese usually needs fewer characters than English, but each hanzi is full-width (about two ASCII cells) and needs 12 px or more to read, so pixel width is often similar and line height grows. Short labels can get wider (OK → 確定).
- Chinese has no letter abbreviations. Keep HP / MP / XP / Lv. in Latin letters where space is tight, or use two-character terms (生命, 法力, 經驗, 等級). Record the choice in the glossary.

## Numbers, dates
- Only if the engine formats them itself. Taiwan and Hong Kong write 1,234.5 (comma grouping, decimal point). Taiwan counts large numbers in 萬/億 (CLDR compact 1.2萬); Hong Kong CLDR data uses K/M. Dates: zh-TW y/M/d, zh-HK d/M/y; long form 2026年3月14日. No plural forms: counts take a measure word (3 把劍, %d 位).

## Wrap tables, paragraph marks, glyph order and code pages
- **Break-space insertion can overflow the game's word or line table.** The crash came several screens later, in a confirmation dialog, so the cause looked unrelated. Break the lines yourself and insert `\n` instead. Pass calls that only measure text (zero-width boxes) through unchanged. An exception handler in the test build that logs the address and the return addresses on the stack led to the caller (Sacred).
- **Paragraph and line marks (`*`, `<pb>`, `<cr>`) are often read as words.** The source always has a space before them. Without it, the last word before the mark was thrown away. Put a break space before the mark and read the end of each paragraph at full size (Eschalon).
- **Some games cut lines by the byte length of the original string.** If the replacement is shorter, its end disappears. Pad with U+200B to the original length (Democracy 3).
- **Decisions based on text length change with the language.** A narration over 600 characters opened a large window; the shorter translation went to the message line instead. Scale the count (Eschalon: Book I).
- **Text aligned with spaces** needs its padding recomputed after translation, and tokens such as `<2>` must not be split at a line end (Gothic 3).
- **A character that touches the right edge of the box may be dropped by the renderer.** Wrap 1-2 pixels earlier (X3).
- **Never reorder glyphs after release; append only.** Saves may store text as positions in the font atlas, or as your custom codes (Silent Storm, X: Beyond the Frontier). Keep the order in a file and feed it to the font builder.
- **A hard-coded code page garbles typed names.** One game always converted with 1250; replacing it with the system code page for calls from the exe fixed save names (Port Royale 2).
- **Dialog controls choose the code page from the font's character set.** Edit and combo boxes were garbled while labels and buttons looked right; send a font with the right charset (WM_SETFONT) before setting the text (X2).
- **Translated default names become file names.** Save, list, load, overwrite and delete with the default name on a system whose code page is a double-byte one. Hook the A-series file functions, and check `_splitpath` and `_fullpath` in the CRT: a lead byte can swallow the `.` (SpellForce 2).
- **Thin strokes fade when they fall between two pixels.** Render at 4x, try quarter-pixel shifts, and keep the sharpest result; leave a 1-pixel border around each glyph (Gothic II).
- **Switch off synthetic italics** for scripts that have none; they left stray marks (Gothic 3).
- **Line height**: a font with large ascent and descent makes message boxes too tall. Reducing the metrics to about 1.2 em fixed it (Sacred).
- **Selection shown by background colour**: if you draw text yourself, check GetBkMode and fill the band, or the selected line looks like the others (The Longest Journey).
- **High-resolution overlay**: record when each glyph was drawn and drop older glyphs that overlap newer ones, or text from the previous page shows through (Betrayal at Krondor).
- **Check where a font file came from.** The font installed with the OS and the freely licensed one can share a name; compare hashes with the official download before you bundle it. Their glyph sets differ too (Gothic, Rune Classic).
