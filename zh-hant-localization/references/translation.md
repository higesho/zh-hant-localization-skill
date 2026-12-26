# Translation pipeline

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Traditional Chinese. Sourced facts: [zh-hant-notes.md](zh-hant-notes.md).

## Standard flow
```
extract.py       source -> src.json / units.json (ID, speaker, context, max width/bytes, gender tags)
chunk(s).py      chunks in dialogue order with speakers (text/chunks/cNNN.json)
(translate)      light-model subagents (Haiku class) via Workflow: 7 agents x 4 chunks, max 20 concurrent
check_chunk.py   tokens, tags, length, untranslated, simplified-character and mainland-term lint
merge.py         priority fixes.json (English key) > fixes_auto > out/; normalizes punctuation
postfix.py       postfix.tsv (term unification; then postfix_hk.tsv for a Hong Kong build); * and regex
make_patch.py    patch blob, data files, TLK
make_font.py     collect every character used, check glyph coverage and the encoding (CP950 or codes.json)
build.bat [test] build the DLL; make_release.py zips (refuses a test DLL)
```

## Choosing the variant
- **Default zh-TW.** Taiwan vocabulary, MOE glyph forms, 「」 quotes. Hong Kong players read Taiwanese Traditional text, and many publishers ship one Traditional text for both markets (PlayStation does). A dedicated zh-HK build changes vocabulary (Minecraft: 喪屍 for zombie, 返回主畫面, 遊戲選單, 畫面質素), the glyph subset (Noto CJK HK) and the date order (d/M/y).
- **Never derive the text from a Simplified translation by character conversion alone.** OpenCC s2t converts characters; s2tw adds Taiwan character variants; s2twp also swaps some phrases (软件 → 軟體). None of them fixes mainland grammar, idioms, transliterations or register, and one-to-many characters (发 → 發/髮, 后 → 後/后, 干 → 乾/幹/干) need context (list them with `--ambiguities`). Translate from the English.
- **Write the Chinese that Taiwanese players actually read**: Taiwanese-published games, platform UIs, novels and comics. Microsoft and Netflix guides are corporate house styles: follow them only where they match real usage.

| Concept | zh-TW | zh-CN (avoid) |
|---|---|---|
| save / load | 儲存 / 讀取, 載入 | 保存 / 读取, 加载 |
| settings / default | 設定 / 預設 | 设置 / 默认 |
| software / program | 軟體 / 程式 | 软件 / 程序 |
| network / information | 網路 / 資訊 | 网络 / 信息 |
| video / screen | 影片 / 螢幕, 畫面 | 视频 / 屏幕 |
| mouse / fullscreen | 滑鼠 / 全螢幕 | 鼠标 / 全屏 |
| folder / file | 資料夾 / 檔案 | 文件夹 / 文件 |
| help | 說明 | 帮助 |
| screenshot | 螢幕擷圖, 擷取畫面 | 截图 |
| quit game | 離開遊戲 | 退出游戏 |
| zombie | 殭屍 (HK 喪屍) | 僵尸 |
| quality (graphics) | 畫質 (HK 畫面質素) | 图像品质 |

Sources and the rows not yet confirmed: [zh-hant-notes.md](zh-hant-notes.md).

## Register and speech style
- **Address the player with 你** in menus, tutorials and system messages: that is what game text in Taiwan uses (Minecraft "你死了！", a Taiwanese studio's store text). 您 belongs to legal, account and shop-clerk politeness; Microsoft's software guide uses 您 everywhere (corporate), PlayStation support pages too.
- **Per-character speech style is the main register tool** (Chinese has no verb forms for it): 您 vs 你 toward the player, 本王/朕/在下/老夫/俺/咱/本姑娘 as self-reference, classical particles (之、乎、也、矣) and four-character phrases for old or noble speakers, 武俠 style (閣下, 姑娘, 少俠, 前輩, 晚輩) only where the setting supports it, sentence-final particles (啊、吧、呢、嘛、喔、啦) for casual speech. Decide them in the character sheet before translating.
- **Gendered pronouns follow the original:** 他 (male), 她 (female), 牠 (animal), 祂 (deity), 它 (thing). Second person: 你 by default; 妳 is the MOE form for addressing a woman. Choose one policy per title (妳 for every female addressee, or 你 throughout) and record it in the style sheet; with a gender token, keep one string per player gender. Do not rewrite to avoid gendered pronouns (a Microsoft rule that is not adopted).
- **No plural marking:** add 們 only for people and only when the number matters; never 劍們.
- **Measure words** are required with numbers and demonstratives: 一把劍, 三瓶藥水, 兩位騎士, 這隻龍, %d 枚金幣. A "%d %s" template needs the measure word chosen per noun (tag it in the item table) or a neutral 個 only where it reads naturally.

## Runtime-assembled text
- **Word order:** modifiers come first. Long Sword → 長劍; Sword of Fire → 火焰之劍; Merlin's Staff → 梅林的法杖; "You hit the orc with %s" → 你用%s擊中了獸人. English templates that put the variable last often need it in the middle: reorder the template, do not translate fragments.
- **Measure words in counts:** "%d %s" → "%d %s%s" with the measure word from the noun's tag, or "%s ×%d" in inventories.
- **No articles or agreement**, but nouns still need tags for measure words and for 他/她/牠.
- **Lists:** 、 between items, 和/與/及 before the last; no serial comma. "A, B and C" → A、B和C.
- **Spaces:** no spaces between hanzi; remove the spaces English templates put around %s when the inserted text is Chinese. Decide in the style sheet whether a space goes between hanzi and Latin/digits (Microsoft software style puts one, books usually do not).
- **Player gender:** 他/她 for the protagonist, 兒子/女兒, 先生/小姐, 少爺/小姐 in address. Keep a male and a female string per gender token (like dialog/dialogF in BG/EE). If the engine has no token, add one: read the player's sex from the game state and pick the string at draw time.

## Before translating
- **Glossary and style sheet** fixing each speaker's address form and self-reference (SpellForce 2).
- **Proper nouns and context-heavy texts with a stronger model (Sonnet class), body text with the light model** (fheroes2).
- **Reuse existing translations.**
  - Sister titles by exact English match (TFTD from UFO 559 lines, HoMM1 from HoMM2 689, FiD from SF2 21,093).
  - Official Traditional Chinese releases of the same game on other platforms, tie-in novels published in Taiwan, and earlier official releases: follow their proper nouns and terms (Dungeon Lords used an official release this way).
  - Fan wikis (FoT, Elite) and community translation mods (DA:O, Darkest Hour), including Taiwanese forum translations: **check the licence and ask the authors; do not copy without permission.** If the English changed, take a line only when its % formats match. A community Simplified translation is not a source text: translate from English.
  - Existing proper nouns beat glossary guesses (BG2EE). One series-wide glossary (classes, races, alignments, skills) for every title.
- **Transliteration:** use Taiwanese conventions and established Taiwanese translations (NAER place names: 雪梨, 紐西蘭; well-known characters and authors as published in Taiwan). Separate given name and surname with the 間隔號 only if the style sheet chooses it (MOE handbook uses it; Netflix forbids it in subtitles). Keep one transliteration per name everywhere.
- **Length:** give the translator each field's limit in full-width characters and bytes (2 per hanzi in Big5/custom codes, 3 in UTF-8). Read loader limits from the exe (MOO2). Enforce fixed fields at merge (Dungeon Lords 21/31 bytes; HoMM3 hero names 6 characters); overflow corrupts stats or crashes (Dungeon Hack). Too-tight limits make the model drop terms; fix with regex afterwards (Stronghold). What cannot fit stays English and is listed (UA).
- **Hotkeys:** a Chinese label has no letter to underline. Keep the original letter and show it: 離開(Q), 選項(O), "[Q] 離開" (Microsoft software style: 結束(&T)). Unique per menu; press every key before release.

## After translating: bilingual review
**After the format checks, always check meaning against the source**; character sheet and glossary first, body after. See [review.md](review.md).
- Build the character sheet before translating, from introductions, pronouns and lines.
- Decide short terms from kind, definition and usage (general-goods Plate = 盤子, not 板甲).

## Strings the game compares: do not translate
**Strings the game compares, stores or parses stay English; translate only at draw time.**
- **Detection:** intersect strings in scripts/data with exe constants; for each hit, check the exe: push offset then strcmp/strncmp means a keyword. List them in the builder's NEVER list (keep_en.json).
- **Cases:** Dark Sun END/CLOSE/MAP/BOOK (translated, conversations stalled); Wizardry 7 answer lists `{02}…/`; Arena's Seth temple name (same padding as the compare source); BTTF LED dates, `[empty]`, resource IDs (HoMM4 "Middle" crashed); cheat codes (MOO1/2), NPC party names (Ravenloft), "paragraph N" (Wasteland); name tables that build sprite file names (HoMM1: keep an English copy, repoint); literals merged with config keys (BaA), save names, input fields.
- **Save-folder and profile names stay English** (BG2EE: "disk full" on one reporter's PC). Chinese folder names add code-page bugs.
- **Translated labels compared with English: map back before the compare** (Arcanum follower commands).
- **Engines using a name's first N letters** for compares or file names: keep a Chinese→English map (LoL voice files, Ultima V JOIN).
- **Words used as exe literals and in file I/O:** handle each use separately (Eschalon EMPTY).
- **Typed answers and passwords:** Chinese input needs an IME, which most old games cannot receive. Keep English input and show the keyword: 「鎮長（MAYOR）」 plus 「請以英文輸入答案」. If the patch hooks the compare, accept both.
- **Riddles:** never print the answer. Check needed numbers and names survived (MM3). Multiple choice: the answer, decoys, "type it yourself" (Bard's Tale). Manual-lookup copy protection is the opposite: showing the answer is fine.

## LLM pitfalls and post-processing
- **Deduplicated short strings lose context:** E/N/S/W (東/北/南/西 vs letters on a compass), Space (太空 vs 空白鍵), Save → 拯救 (rescue) vs 儲存, Open → 營業中 (shop sign) vs 開啟, "OK" → 普通. Review short UI strings separately (ui_short.py); fix per ID (keyfix.json).
- **unify_dupes erases per-speaker variants** (Geneforge). A line shared by several speakers must fit each of them; split it per speaker where the engine allows (Arcanum).
- **Glossary general words get over-forced** (Divine Divinity). Unify by explicit replacement, not fuzzy (DA:O Shade/Fade).
- **Names:** letters dropped or altered (Hexplore dropped é); names that should stay get translated (Stone, Hawk). Restore % format case (HoMM4).
- **Lyrics may be refused**; translate by hand (DA:O). Reject fixes that drop English brand names (Elite). No 「」 the English lacks (SpellForce).
- **Chinese-specific:**
  - Simplified characters leaking into the output (这 说 们 还 发 后 里 时 么 为), and mainland vocabulary (视频, 软件, 默认, 质量 for quality settings, 信息, 鼠标, 保存, 屏幕).
  - Wrong one-to-many conversions in Traditional output: 后/後 (queen / after), 发/髮/發, 干/乾/幹, 里/裡/裏, 台/臺/颱, 系/係/繫, 制/製, 准/準, 余/餘.
  - Japanese glyph forms or words when the model has seen Japanese: 説 for 說, 歩 for 步, 様, 勇者様, の for 的.
  - Translationese: chains of 的, passive 被 overuse, "当…的时候" calques, 一個 before every noun, pronouns in every sentence (Chinese drops subjects).
  - 的/地/得 confusion; 在/再; 做/作; 帳/賬.
  - Half-width punctuation inside Chinese text (, . ? ! : ;), English quotes "" instead of 「」, three ASCII dots instead of the style sheet's ellipsis, "—" single dash for 破折號.
  - 您 and 你 mixed within one speaker; modern slang (超、很扯、OK啦) in a medieval setting unless the original is slangy.
- **False "keep English" detection** ("Ghost Planet 1.1" taken as a file name, HoMM2). Split long texts: empty pieces marked "-" (Gold Box).

## Check scripts
- **check_all.py:** MISSING / TOKENS / ASCII_PUNCT / SIMPLIFIED / MOJIBAKE / NO_GLYPH / NOT_IN_CP950 (SpellForce 2).
- **Lints:** simplified characters (a set of characters that exist only in Simplified), mainland-term list, register vs sheet (lists in [review.md](review.md)); name_scan.py, glosscheck.py for transliteration variants.
- **English left / missed extraction:** scan_gap.py, cache_scan.py.
- **Overflow:** texttest.py (every string through width, wrap, draw).
- **qa_text.py:** conditional prompts, quantity fragments, color spans (Eschalon). *_slots.py: shared pointers.

## Voice and movie transcription
- faster-whisper with word timestamps; re-run some videos with VAD off.
- movie_words.py → movie_units.py (FIX dictionary) → hand translation into movies_zh.txt → movie_build.py → gen_moviesub.py (FoT, SpellForce, KOTOR, DeathKeep).
- Subtitle norms (Netflix, corporate but close to Taiwanese TV practice): 16 characters per line, 2 lines, adults about 9 characters per second; full-width punctuation; no 、，。 at the end of a line; break at punctuation or between phrases, never inside a word; two speakers with "-"; titles in 《》.

## Review builds (for helpers)
- F12 toggles English/Chinese and shows bilingual-table IDs (MOO2, BaA). ID tags in short fixed fields crashed; test save/load.
- Review code inside `#review{ }` markers, stripped at release (pkg.py); rebuild the normal version afterwards.

## Post-release fixes
- `fixes.json` (English key, highest priority). If re-extracting shifts IDs, add via fixes (HoMM6). Per-key overrides (keyfix.json); output without overrides must stay byte-identical (HoMM7).
- Translation in a UTF-8 TSV outside the DLL: players can fix it, fewer AV false positives (W3, Darkest Hour).

## Template and list pitfalls
- **Strip placeholders before testing "English left?"** `$day`, `=name=`, `*x*` counted as English and good templates were discarded (CoQ).
- **Reorder "A, B and C" → 「A、B和C」 only when every item is translated.** Passing capitalized words as names turned "Save and Quit" into 「Save、Quit」.

## Names, shared lines and leftovers
- **Names in scripts must match the translated table.** `drop_item (Name)` found no match and created the last item in the table instead. Translate every script that looks names up, or none (Eschalon).
- **A lookup without a match can loop forever.** A shop scanned its list until a name was found. If you map translated names back to the source, make sure every name used in scripts has an entry, and report names that map back to two sources (Eschalon: Book III).
- **Hints that paraphrase an item name can collide with another item.** "The sword of courage" was translated as the name of a different sword. Check the item number in the event data (Might and Magic II).
- **Glossary entries of one kind overwrite another kind.** A creature got the name of its trophy, and a skill the name of a profession. List every row where the glossary replaced a better translation (Gothic 3).
- **The same choice text used by several characters** needs either a neutral voice or a key that includes the place of use (Gothic II). For other words with one spelling and two meanings, key by the preceding string (The Quest).
- **Tokens may expand to whole phrases.** A key token became "press 'z'" or "hold 'z'"; write the rest of the sentence to follow that. Test each token type once (Sniper Elite).
- **Runtime word order**: mark the slots, then reorder in one function just before drawing ("Slay 8 X", prefix + item + suffix) (Din's Curse, SpellForce 2).
- **Half-translated lines pass the untranslated check.** Log lines that mix a translated part and a source part (Return to Krondor), and finally read every line that contains only Latin letters; a choice "END" had been missed (ArcaniA).
- **Lines the original gets wrong.** If a label and its action are swapped in the source, translate what actually happens, and note it (Ten Dates, Geneforge 5).
- **Know the order of your override files.** Layers applied after the term replacement keep old terms. Run the term check on the merged result, not on the inputs (Return to Krondor, Queen's Wish 2).
- **Sequels**: reuse by ID + source text first, then by source text alone. For one expansion only about 4,500 lines were left to translate (Gothic 3: Forsaken Gods).
