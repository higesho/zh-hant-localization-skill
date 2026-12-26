# Bilingual review (meaning check after translation)

Cases cited in parentheses come from Japanese localization work; the lessons carry over to Traditional Chinese.

**Before release, compare the translation with the source line by line.** Format checks (length, encoding, tokens, untranslated text, glossary application) find no meaning errors at all. A title shipped without this step had to be fully re-reviewed after players reported errors (Spiderweb Software RPGs).

Error rates found by review (a title of ~18,000 sentences):
- Body text: ~1.2%
- Per-character notes (character sheet): ~4.5%

One error in the character sheet or glossary spreads to many lines and names, so fix those before the body text.

## Sources of errors (cut them off at translation time)

### Character sheet (speech-style sheet)
- **Notes written by the first agent and inherited by later ones spread errors.** With parallel chunks, the first agent guesses the character from a name and a few lines without the introduction; later agents conform, and the error runs through the whole game.
  - Example: an innkeeper woman became a "haughty scholar"; a fortress's chief administrator became a "timid young apprentice", and that voice entered dozens of lines.
  - In Chinese the damage shows in self-reference and particles: a steward who calls himself 小的 or 在下, a queen who says 俺, a girl who speaks with 老夫's classical endings; and in pronouns: 他 for a woman, 她 for a man, 它 for a pet that should be 牠.
- **Build the sheet before translating, from evidence, with a stronger model.** Decide from:
  1. The introduction: the narration at first appearance ("A tall, matronly woman ...").
  2. Counts of he / she pronouns in narration.
  3. All of the character's lines (at least the original manner: polite or coarse, broken speech, archaic).
- **Record per character:** gender (write "unknown" explicitly), how they address the player (你 / 您 / 閣下 / 汝), self-reference (我 / 本王 / 在下 / 老夫 / 俺 …), formality, particles and quirks. No gendered self-reference (本姑娘, 老子) and no classical or 武俠 style for a character without evidence.
- **Do not group characters by English name alone.** Use "file (town) + name"; different people share names.
  - Examples: mayors of different towns, multiple ghosts or statues, a merchant and a mayor with one name.
  - One speaker code may be shared by many townsfolk. Split the code by file or town where possible; otherwise write for the speakers who actually use the line and list the exceptions for hand fixes.

### Glossary and names
- **Decide short words from kind, definition source and usage.** A name plus one example is not enough.
  - Examples: general-goods Plate translated as 板甲 (should be 盤子), general-goods Scales as 鱗片 (秤), Divine Host as 主人 or 主機 (神聖大軍).
  - Comments in item definitions ("crap items", "junk") and presence in ability lists are clues.
- **Do not fix homographs to one glossary translation** (Ward = rank title vs magical ward; Bolts = 弩箭 vs 閃電). Translate each name-field entry separately.
- **Shortening a name to fit a limit is fine; replacing it with another word or cutting characters into a different name is not.**
  - Not allowed: Drake → 龍; Glantris 格蘭特里斯 → 格特里斯.
  - Always keep personal names; shorten the title ("Trinket Mage Pryss" → 法師普萊絲 is fine; 小飾品法師 loses the name).

## Procedure

```
1 make review jobs (character sheet -> glossary -> body text)
2 review sheet/glossary jobs in parallel -> human checks and applies -> push terms into body text
3 rebuild body jobs (to carry the fixed sheet/glossary) -> review in parallel
4 human checks (read every meaning-type fix) -> apply -> format checks + lints -> build -> release
```
- **Two variants:** if a zh-HK build was adapted from zh-TW, review zh-TW fully, then review the adaptation diff (lines that differ beyond table substitutions) plus the variant lint.

### 1. Make jobs
Three kinds; one job = 1,000–2,000 lines (~400 units).

- **Character-sheet job:** per character:
  - current notes
  - English introduction
  - he-type / she-type counts in narration
  - number of lines and sample translations (ZH examples), including the address form and self-reference actually used
- **Glossary job:** per term:
  - English, current translation
  - kind (person, monster, item, ability, quest name, in-text term)
  - length limit in characters/bytes
  - definition notes (comments in definition files)
  - usage examples
- **Body job:** in dialogue order.
  - At the top: the sheet entries for characters in that range and the glossary table.
  - Each unit: `@key [kind] {speaker}` with EN / ZH, the length limit, and a hint whether it is a fragment displayed joined to its neighbors (runtime-assembled, %s with unknown noun).
  - Identical source + identical translation listed once; a fix applies to all.
  - Add mechanical suspicions as `Note:` lines (see the lint lists below). Tell the reviewer to check each one and fix only real errors.

### 2–3. Parallel review
- Reviewers are a stronger model (Sonnet class). Do not have the light model review its own output.
- Run about 15 in parallel; start the next as each finishes.
- Reviewers return only the fixed units as JSON.
  - Shape: `{"key", "type", "why", "zh"}`
  - `type`: meaning / omission / addition / tone / speaker / term / fragment / pronoun / variant
  - `zh`: the full text of the fixed unit
- Check returned JSON with a script: key exists, token rules, length limit, delimiter count, leading/trailing whitespace, simplified-character and mainland-term lint, encoding coverage (CP950 or codes.json).

### 4. Human check and apply
- **meaning / omission / addition / speaker / fragment: read all, with source, old and new side by side.**
- tone / term / pronoun / variant: read the list of reasons (why), open the source only for doubtful ones.
- Rejected fixes go to a reject list; hand rewrites to a manual list that beats reviewer output. Log what was applied; back up first.
- **If the glossary overrides body text, fix the glossary entry too.** Glossary-locked strings (quest names etc.) revert otherwise.
- After applying, redo format checks, lints, term propagation and the build.
- State in the release notes that the text was checked against the source, and the main error types.

## Mechanical flags for Traditional Chinese (`Note:` lines and post-checks)
- **Simplified characters:** any character that exists only in Simplified (这 们 说 还 时 发 后 里 为 么 应 进 对 个 东 门 车 书 长 马 鱼 鸟 龙 …). Build the list as characters that change under OpenCC t2s but are not themselves Traditional.
- **Mainland vocabulary:** 视频/視頻, 软件/軟件, 默认/默認, 信息 (as "information"), 鼠标/鼠標, 屏幕, 保存 (for saving a game; PlayStation's 保存資料 is an accepted exception), 质量/質量 for quality settings (Taiwan 品質, 畫質), 菜单/菜單 (Taiwan 選單, 目錄), 文件 (for a file; Taiwan 檔案), 网络/網絡 (Taiwan 網路), 硬件 (硬體), 程序 (程式), 打印 (列印), 激活 (啟用), 登录 (登入), 视图 (檢視).
- **One-to-many conversion errors:** 後/后 (后 only "queen"), 髮/發, 乾/幹/干, 裡/裏 consistent per style sheet, 颱/台/臺 consistent, 製/制, 準/准, 餘/余, 鬆/松, 範/范, 衝/沖, 鐘/鍾.
- **Japanese leakage:** 説 歩 様 気 絵 円 の; Japanese honorific 様 / 殿 after names.
- **Punctuation:** half-width , . ? ! : ; between hanzi; "" or '' instead of 「」『』; ... or a single — where the style sheet says …… / ──; 、 vs ， in lists; space before full-width punctuation.
- **Pronouns vs sheet:** 他/她/牠/祂/它 against the character's gender and kind; 你/您/妳 against the sheet's policy and the addressee; 您 and 你 mixed in one speaker's lines; self-reference changing within a character.
- **Measure words:** "%d %s" templates without a measure word; 一個 used for people where 一位/一名 is expected, or for swords (一把), books (一本), potions (一瓶).
- **Consistency:** counts of each transliteration variant of a name (雷斯/萊斯), and of terms written two ways.

## What to put in the reviewer instructions
- The goal is fixing errors, not polishing wording to taste. When unsure, do not submit.
- No skimming. Read 250 lines at a time to the end; for each unit map every EN clause, subject, object, negation and number to ZH.
- Errors to catch:
  - **Polysemy and syntax misreadings.** "Haste is requested" (hurry, please) → 要求加速術 (spell name); "So I gathered" (so it seems) → 所以我收集了; "more than one space" (two or more squares) → 一格以上.
  - **Subject/object reversal.** "You know what I know", "If I were you".
  - **Negation, wish and certainty confused.** "I hope ..." → 應該是…; "You can't return" → 你不必回來.
  - **Literal idioms.** "as far as I can throw one"; "rolls her eyes" → 轉動眼珠 (翻了個白眼).
  - **Onomatopoeia misread.** "Hawk! Ptooo!" (hawking and spitting) → 老鷹！.
  - **Omitted sentences and additions** not in the source.
  - **Speaker swaps:** player-side lines translated as NPC lines.
- Tone: the sheet is the authority, narration's he/she overrides it. Party lines follow the player character's gender through a gender token (add one in the patch if the engine lacks it). Narration does not address the party in a register that contradicts the style sheet.
- Before applying a sheet entry to a same-named character, confirm identity from the introduction or location.
- Respect length limits and token rules. When fixing tone, fix every pronoun, self-reference and particle in the line.
- Do not "fix" correct Taiwanese usage toward mainland or Hong Kong usage, or the reverse in a zh-HK build.
- Final reply: count, breakdown by type, keys of the 3 most serious fixes only (no full text).

## Fixes not to apply
- Tone fixes applied to a different character with the same name (giving a young female ghost another ghost's 吾/汝).
- Names over the length limit; fixes that cut characters from a name or replace part of it with another word.
- Fixing a homograph general word to one glossary translation.
- Changing the spelling of only some entries so they no longer match the rest (if some entries cannot be fixed within limits, keep them all consistent).
- With English-keyed lookup, rewording a one-word shared fragment (verb "break" in DidX, standalone "more"/"less") for one context; every other use of that English changes too.
- Rewriting a line shared by both player-gender paths into one gender, or replacing 他/她 with neutral wording.
- Conforming to general words in an auto-built bilingual table (capitalized ordinary words: Great, Around, A rope). Build those tables only from proper-noun-like terms: multi-word, all-capitalized entries.
- Conforming to bilingual tables that disagree with each other (Freehold vs Yd Freehold translated differently). Count which form dominates the current text, pick one, unify via manual.json (Caves of Qud).
- Reviewer Chinese that reads unnaturally. Where English leaves a relation open (brother → 哥哥 or 弟弟, cousin → 堂/表, uncle → 伯/叔/舅), pick one in Chinese, record it in the sheet, and rewrite the line by hand.

## Making sure the review is complete and lands in the right rows
- **Write the reading range as numbers in the request.** "Read to the end" is not enough: 3 of 44 reviewers stopped after about 500 of 1,650 lines and reported the job as done (Queen's Wish). Count the lines first and write, for example: `The file has 1782 lines: read it with offsets 1, 251, 501, ... (limit 250 each) until line 1782 and review every unit; stopping early is not acceptable.`
- **Require the last line number read in the reply**, and compare it and the number of tool calls with the file length. If it falls short, run the job again from the start.
- **Check that fixes did not shift to a neighbouring row.** After applying, compare each new text with the old text of the rows within 4 lines; high similarity to a neighbour means a shift. This was found in released patches (Geneforge 2 and 3). Tell reviewers to look for it as well.
- **Characters whose lines need a different voice get their own job.** Body jobs fix only part of a broken or dialect voice. Collect all lines of that character and review them together (Jagged Alliance).
- **Review what was added later.** For DLC or a new version, extract the pairs that were not in the earlier review and review only those (Caves of Qud).
- **Search term variants from the game's own name lists**, lower-case item names included. Capitalized words alone miss many. Run a separate term job for the units that contain variants, and tell reviewers which words are also used in a general sense.
- **If following the term table gives an unnatural sentence, suspect the table.**
- **Placeholders that the game fills with source text**: rewrite the sentence without them and record it as a manual fix, even if the token check complains.
- **Do not split sentences at key markers** into choice parts; the pieces end up in other sentences.
- **Check subtitle fixes against the sound.** A reviewer can be misled by an error in the transcription.
- **Same name, different person**: a name mentioned in dialogue may be the nickname of someone else (Jagged Alliance 2).
