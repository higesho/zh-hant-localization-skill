# Traditional Chinese as the source language

Notes for translating a game written in Traditional Chinese (Taiwan, Hong Kong) into other languages. Sources: CP950 = Unicode CP950.TXT and Python codec checks; CLREQ = W3C Requirements for Chinese Text Layout (https://www.w3.org/TR/clreq/); MOE-P = 教育部《重訂標點符號手冊》; MOE-D = 教育部《重編國語辭典修訂本》; NF = Netflix Chinese (Traditional) Timed Text Style Guide; HKSCS = Hong Kong CCLI. Items marked *unverified* are common knowledge not checked against a source.

## Finding and extracting the text
- **Encodings to try, oldest first:** Big5 / CP950 (DOS and Windows-era games), Big5-HKSCS (Hong Kong software), UTF-8, UTF-16LE (Windows wide strings, .NET, Unity serialized strings).
- **Big5 byte pattern:** lead 0xA1–0xF9, trail 0x40–0x7E or 0xA1–0xFE (CP950). Common markers to grep for:

| Text | Big5 | UTF-8 | UTF-16LE |
|---|---|---|---|
| 的 | AA BA | E7 9A 84 | 84 76 |
| 是 | AC 4F | E6 98 AF | 2F 66 |
| 你 | A7 41 | E4 BD A0 | 60 4F |
| 了 | A4 46 | E4 BA 86 | 86 4E |
| 「 」 | A1 75 / A1 76 | E3 80 8C / 8D | 0C 30 / 0D 30 |
| ，。 | A1 41 / A1 43 | EF BC 8C / E3 80 82 | 0C FF / 02 30 |

  A run of byte pairs with leads A4–F9 and many A1 4x punctuation pairs is almost always Big5 text.
- **ASCII-range trail bytes:** a Big5 string can contain bytes that look like `\ @ [ ] ^ { | } ~` and letters; tools that split on `\` or treat `%`/`{` as markup corrupt it. 88 CP950 characters end in 0x5C (許 功 蓋 …) (CP950). Extract with a lead-byte-aware scanner, never with a byte regex for printable ASCII.
- **Strings may hide inside "ASCII":** text scanners that look for runs of 0x20–0x7E miss Big5 completely; scan for valid double-byte pairs instead.
- **Characters outside CP950:** Hong Kong games may use HKSCS code points (lead bytes 0x81–0xA0 and 0xFA–0xFE) for Cantonese characters such as 嘅 啲 咗 嚟; decode with big5hkscs, not cp950 (CP950, HKSCS). Company-specific user-defined characters (EUDC) in the same ranges need the game's own font to read.
- **Fonts in old games:** usually fixed-cell bitmap fonts with full-width hanzi and half-width ASCII; cell sizes such as 16×16 or 24×24 are typical (*unverified*). Proportional Latin was rare, so English text in the same engine needs a new font or a width table.
- **Engines and tools:** check for Unity (TextMeshPro assets, I2 Localization), RPG Maker (JSON/rvdata2 strings), Ren'Py, Godot, and in-house engines with packed archives; identify the engine before writing an extractor (*unverified as a market list*).

## What the source does not mark (the translator must decide)
- **Number:** nouns have no plural; 們 appears only on pronouns and some person nouns. 劍 can be one sword or several.
- **Definiteness:** no articles. 那個 / 這個 mark demonstratives only.
- **Tense:** verbs do not inflect; aspect particles (了 completed, 過 experienced, 著 ongoing) and time words carry it. A line without them can be past, present or future.
- **Subject and object:** often dropped when clear from context; a whole dialogue can run without 我 or 你.
- **Gender in speech:** 他 and 她 sound the same (tā); a voiced line does not show which. Written 他/她/牠/祂/它 do distinguish (male / female / animal / deity / thing) (NF), and 妳 marks a female addressee (MOE-D), but many writers use 你 for everyone.
- **Politeness level of the target:** 您 vs 你 is the only grammatical honorific; formality otherwise lives in vocabulary and self-reference.

## What the source marks that targets may lose
- **Kinship precision:** 哥哥/弟弟 (older/younger brother), 姊姊/妹妹, 伯父/叔叔/舅舅 (father's older brother / father's younger brother / mother's brother), 堂/表 cousins. Plot can depend on it.
- **Measure words** carry shape or category (一把劍, 一隻貓, 一位客人, 一頭牛); usually dropped in translation, but 位 adds politeness.
- **Self-reference as characterization:** 在下 (humble), 老夫 (old man), 本座/本王/朕 (rank), 小的 (servant), 俺/老子 (rough), 人家 (coy). The same "I" in English loses it.
- **Script choice itself:** Traditional characters, classical particles (之 乎 者 也) and 四字成語 signal register; a flat target loses the period feel.

## Layout assumptions that break
- **No spaces between words** and line breaks between any two characters, with 避頭尾 rules (CLREQ). Space-wrapping target languages need the original wrap code replaced or a new wrap.
- **Fixed full-width cells:** boxes are sized in characters (e.g. 8 hanzi per button); English usually needs several times the width (*unverified ratio; measure*). Name fields limited to 4–6 bytes (2–3 hanzi) cannot hold Western names.
- **Line height** is set for 12–16 px hanzi; Latin with descenders and accents may need different metrics.
- **Punctuation** is full-width and centred in Taiwan/Hong Kong (MOE-P, CLREQ); 《》 marks titles, 「」 speech, ── and …… take two cells (MOE-P). Map each to the target's conventions.
- **Vertical text** appears in title art, scrolls, signboards and some menus; it may need redrawing as horizontal text.
- **Phonetic annotation** (注音 zhuyin beside characters) appears in children's material; the target usually drops it.

## Style features needing equivalents
- **Registers:** modern colloquial Mandarin; written formal; 武俠 (martial-arts fiction) diction with 閣下, 少俠, 前輩, 晚輩, 江湖; classical Chinese in quotes, inscriptions and poems. Decide a target register per character.
- **Idioms and allusions:** 成語 (four-character idioms) and 歇後語 (two-part allegorical sayings) carry meaning by allusion; translate the meaning, not the image.
- **Wordplay:** homophone puns are common (tones ignored); character-decomposition riddles (拆字) and couplets (對聯) have no direct equivalent; riddles that depend on them need rewriting or notes.
- **Dialects:** Taiwanese Hokkien and Hakka words in Taiwanese games; Cantonese written forms (嘅 唔 冇 佢) in Hong Kong text. Render as dialect or register in the target, not as errors.
- **Names:** Chinese names are surname first. Romanization in Taiwan varies (Hanyu Pinyin, Wade–Giles-style passport spellings, Tongyong); Hong Kong uses Cantonese-based spellings (*unverified*). Use the game's own romanization if any; otherwise pick one system and keep it. Transliterated Western names (雪梨 = Sydney) should be mapped back to the original spelling, not romanized.
- **Onomatopoeia and particles:** 啊 吧 呢 嘛 喔 啦 shape tone; translate the attitude (softening, urging, surprise), not the sound.

## Common LLM / MT misreadings
- **Japanese shared characters:** words written the same with different meanings in Japanese (勉強 = reluctantly in Chinese, to study in Japanese; 大丈夫 = a true man vs all right) (*unverified list*).
- **Taiwan vs mainland meanings:** words whose sense differs by region (*unverified examples*: 土豆 peanut in Taiwan, potato on the mainland; 窩心 heartwarming in Taiwan, aggrieved on the mainland). Check the game's region.
- **Dropped subjects** reassigned to the wrong person; 你 assumed male; 他們 assumed all-male (it is also used for mixed groups).
- **Aspect read as tense:** 了 translated as past even when it marks a change of state ("下雨了" = it has started to rain).
- **Classical text** parsed as modern; 成語 translated literally.
- **Character conversion artefacts:** text converted from Simplified may contain wrong Traditional forms (後/后, 髮/發, 乾/幹); read the intended word, not the character.
