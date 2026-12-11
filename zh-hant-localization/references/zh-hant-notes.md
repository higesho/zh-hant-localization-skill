# Traditional Chinese reference notes (sourced)

Facts the other files rely on, with their sources. Where sources disagree, both are given; pick one per title and record it in the style sheet. Items under "not yet confirmed" are common knowledge that no source checked here states.

**Policy: follow the target culture.** Write the Chinese a Taiwanese (or Hong Kong) player actually reads in games, comics, novels and platform UIs. Microsoft and Netflix guides are corporate house styles: they are recorded here as one source and labelled as such where they differ from real usage. Their social-policy rules (gender-neutral rewording, avoiding 他/她 in generic references) are not adopted; characters keep the gender the original gives them (他/她/牠/祂, 你/妳 by the style sheet), and player-gender lines get one string per gender.

## Sources
| Short | Source |
|---|---|
| MS-ZHT | Microsoft Chinese (Traditional) Localization Style Guide (Taiwan) — https://aka.ms/chinese-traditional-styleguide (corporate house style) |
| MS-ZHS | Microsoft Chinese (Simplified) Localization Style Guide — https://aka.ms/chinese-simplified-styleguide (only for mainland comparison) |
| NF | Netflix Chinese (Traditional) Timed Text Style Guide — https://partnerhelp.netflixstudios.com/hc/en-us/articles/215994807 (corporate house style) |
| MOE-P | 教育部《重訂標點符號手冊》修訂版 — https://language.moe.gov.tw/001/upload/files/site_content/m0001/hau/haushou.htm |
| MOE-D | 教育部《重編國語辭典修訂本》 — https://dict.revised.moe.edu.tw/ |
| CLREQ | W3C Requirements for Chinese Text Layout — https://www.w3.org/TR/clreq/ |
| CLDR | Unicode CLDR JSON, zh-Hant and zh-Hant-HK (numbers, currencies, ca-gregorian, delimiters), plural and ordinal rules — https://github.com/unicode-org/cldr-json |
| CP950 | Unicode mapping table https://www.unicode.org/Public/MAPPINGS/VENDORS/MICSFT/WINDOWS/CP950.TXT ; byte checks run with Python's cp950 and big5hkscs codecs |
| B5 | Wikipedia "Big5" (secondary; history, ranges, ETen extensions) — https://en.wikipedia.org/wiki/Big5 |
| HKSCS | Hong Kong Government CCLI, "What is HKSCS" — https://www.ccli.gov.hk/en/hkscs/what_is_hkscs.html |
| MS-CP | Microsoft code page identifiers — https://learn.microsoft.com/en-us/windows/win32/intl/code-page-identifiers ; LCIDs — MS-LCID https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/ |
| IME | Microsoft Traditional Chinese IME — https://support.microsoft.com/help/5001290 |
| OCC | OpenCC — https://github.com/BYVoid/OpenCC |
| STEAM | Steam client strings steamui_tchinese.txt / steamui_schinese.txt — https://github.com/SteamDatabase/SteamTracking |
| MC | Minecraft Java 1.21.4 zh_tw / zh_hk / zh_cn.json (community-translated, shipped officially) — https://github.com/InventivetalentDev/minecraft-assets |
| WES | Battle for Wesnoth zh_TW.po (community) — https://github.com/wesnoth/wesnoth |
| PS | PlayStation support, /zh-hant-tw/ and /zh-hant-hk/ — https://www.playstation.com/zh-hant-tw/support/subscriptions/ps5-ps-plus-cloud-storage/ |
| RC | Steam store page of a Taiwanese-developed game (Detention 返校), tchinese — https://store.steampowered.com/app/555220/?l=tchinese |
| NAER | 國家教育研究院 外國地名譯名 dataset — https://data.gov.tw/dataset/15211 ; 樂詞網 https://terms.naer.edu.tw/ |
| FONTS | noto-cjk, source-han-sans, LxgwWenkaiTC, Cubic-11, fusion-pixel-font, open-huninn-font repositories on GitHub; GNU Unifont https://unifoundry.com/unifont/ |

Reference dictionaries named by MS-ZHT and NF: MOE-D, 教育部成語典, NAER 樂詞網.

## Variants and register
- One Traditional Chinese text often serves both markets: PlayStation's Taiwan and Hong Kong pages use the same wording (保存資料, 上傳, 主機) (PS). Minecraft ships separate zh_tw and zh_hk files that differ in vocabulary and punctuation (MC).
- Player address in real game text is 你: Minecraft "你死了！" (zh_tw and zh_hk); a Taiwanese studio's store text addresses players with 你 and its legal notice with 您 (RC). Corporate: MS-ZHT requires 您 everywhere in software (plural 你們, not 您們); NF requires 你 in subtitles unless told otherwise. PlayStation support pages use 您 (PS).
- 妳 is the second-person pronoun for women (MOE-D). Third person: 他 / 她 / 牠 (animal) / 祂 (deity) / 它 (thing) (NF lists all five).
- Corporate only, not adopted: MS-ZHT asks for gender-neutral rewording and 其 instead of 他的/她的 in generic references; MS-ZHT also avoids 它 for non-human referents (use 其 or repeat the noun).

## Punctuation (MOE-P unless noted)
- 15 marks: 。，、；： 「」『』 夾注號（ ）or ──…── ？！ 破折號 ── (2 cells) 刪節號 …… (2 cells) 書名號 《》〈〉 (乙式; 甲式 is a wavy underline) 專名號 (underline) 間隔號 連接號 (甲式 —, 乙式 ～).
- Marks occupy one full cell, centred (Taiwan/Hong Kong forms; mainland places 。，、 at lower left) (MOE-P, CLREQ).
- Quotes: 「」 outer, 『』 inner; sentence-final mark inside the closing quote when the whole sentence is quoted (MOE-P, NF). CLDR zh-Hant and zh-Hant-HK: 「」 then 『』.
- 間隔號 between a translated foreign given name and surname (馬克．吐溫) and in 《書名．篇名》 (MOE-P). NF forbids the dot between names in subtitles (corporate).
- 刪節號: MOE-P …… (six dots, two cells). NF: a single … (U+2026) in subtitles. Minecraft zh_tw writes "..." and zh_hk "⋯⋯" (MC). MS-ZHT keeps the English "..." in software (corporate).
- 破折號 ── two cells (MOE-P). MS-ZHT avoids the em dash because it looks like 一 (corporate).
- Opening half of parentheses never ends a line, closing half never starts one; a lone 。 should not form a line (MOE-P).
- MS-ZHT (corporate, software UI): half-width ":" in UI strings, full-width ： in documents; UI names in [ ]; half-width space between hanzi and Latin letters or digits ("2021 年 3 月 14 日"). NF writes "1992年" without spaces. CLREQ: up to 1/4 em of spacing between Han and Latin, not added next to Chinese punctuation.

## Line breaking (CLREQ)
- Never at line start: 、，。：；！？ closing quotes 」』” closing ）》〉 connectors, interpuncts, solidus. Never at line end: opening 「『“（《〈.
- Strict level also keeps —— and …… from starting a line; they are never split across lines.
- Taiwan and Hong Kong do not hang punctuation in horizontal text; compress or push the previous character down instead.
- Latin words are not broken; %, ‰, ° stay with the number before them; currency symbols and +/− with the number after them.

## Encodings
- Big5: defined 1984 by Taiwan's Institute for Information Industry (B5). Lead bytes 0xA1–0xF9 for standard characters (0x81–0xFE declared as lead bytes in CP950), trail bytes 0x40–0x7E and 0xA1–0xFE (CP950, B5).
- Trail bytes in 0x40–0x7E are ASCII: @ A–Z [ \ ] ^ _ ` a–z { | } ~. 88 CP950 characters end in 0x5C (backslash), among them 許 B35C, 功 A55C, 蓋 BB5C, 餐 C05C, 淚 B25C, 擺 C25C, 閱 BE5C, 珮 AF5C, 豹 B05C (CP950).
- CP950 = Big5 plus ETen extensions F9D6–F9FE (碁 銹 裏 墻 恒 粧 嫺 and box drawing) and € at A3E1 (CP950, B5). Not in CP950: 堃 喆 峯 着 脚 綫 and the Cantonese 嘅 啲 咗 嚟 嘢; ™ © ® ½ ² are missing too; all those hanzi are in Big5-HKSCS (checked with codecs).
- Duplicate code points map to one Unicode character (十 at A2CC and A451; 兀, 嗀 have two codes) — a round-trip trap (CP950, B5).
- HKSCS-2016: 5,033 characters (4,591 hanzi) extending Big5; aligned with ISO/IEC 10646 (HKSCS). HKSCS-2008 was the last edition with Big5 code points for every character (B5).
- Windows: 950 = ANSI/OEM Traditional Chinese (Taiwan; Hong Kong) Big5; also 10002 Mac Big5, 20000 CNS Taiwan, 20002 Eten, 51950 EUC Traditional Chinese (MS-CP). LCIDs: zh-TW 0x0404, zh-HK 0x0C04, zh-MO 0x1404, zh-Hant 0x7C04 (MS-LCID).
- Input: Windows ships the Microsoft Bopomofo (注音), Changjie (倉頡) and Quick (速成) IMEs (IME). Typed text arrives through the IME composition window, not as key presses.

## Fonts (FONTS; licences checked in each repository)
- SIL OFL 1.1: Noto Sans/Serif CJK (TC = Taiwan forms, HK = Hong Kong forms), Source Han Sans/Serif, LXGW WenKai TC (inherited glyph forms, merges variants such as 真/眞: unsuitable where they must differ), Cubic 11 俐方體11號 (pixel font from M+ 12r; 4,808 MOE common characters and all 5,401 Big5 level-1), Fusion Pixel Font (8/10/12 px; zh_hant, zh_tw, zh_hk glyph variants; repository code is MIT, fonts OFL), jf open 粉圓 (OFL; hanzi derived from Kosugi Maru, Apache-2.0).
- GNU Unifont: dual OFL 1.1 / GPL 2+ with font exception, 16 px high (FONTS).
- Glyph standards: Taiwan 常用國字標準字體表 (MOE), Hong Kong 常用字字形表 / 香港電腦漢字參考字形 (named in the Fusion Pixel and LXGW READMEs).

## Locale formats (CLDR unless noted)
| Item | zh-TW (zh-Hant) | zh-HK |
|---|---|---|
| Number | 1,234.5 (grouping from 4 digits) | same |
| Compact | 1.2萬, 3億 | 12K, 3M |
| Currency | $1,234.00; NT$ in other locales; 新台幣 | HK$1,234.00; 港元 |
| Short date | y/M/d (2026/3/14) | d/M/y (14/3/2026) |
| Long date | 2026年3月14日 星期六 | 2026年3月14日星期六 |
| Time | 下午3:05 (B/a + h:mm), HH:mm also listed | 下午3:05 |
| Weekdays | 星期日…星期六; short 週日 | same |
| Quotes | 「」『』 | same |
| Plurals | one category ("other") for cardinals and ordinals | same |
- NF (subtitles): half-width Arabic numerals; no comma in four-digit numbers; round numbers in characters (五千, 四十億), never 五千2百; "4點12分"; weekdays in characters; never convert ROC (民國) years.
- MS-ZHT: a number placeholder needs a measure word: "%d 位使用者". Error patterns: 無法… (Cannot/Failed to), 找不到… (Cannot find), 記憶體不足, 建議您… (You might want to).

## Subtitles (NF)
- 16 characters per line, 2 lines, one line unless over 16; bottom-heavy.
- Reading speed: adults 9 characters/second, children 7 (SDH 11 / 9).
- Full-width punctuation only; no 、，。 at the end of a line or subtitle; no !? ?? !!. Two speakers: "-" without a space, one per line. No italics; titles in 《》. Do not use the middle dot between names.

## Game and platform terms
| English | zh-TW | zh-HK | zh-CN (do not use) | Source |
|---|---|---|---|---|
| Settings | 設定 | 設定 | 设置 | STEAM, MC, PS |
| Options | 選項 | 選項 | 选项 | MC |
| Save (game) | 儲存 | 儲存 | 保存 | MC, WES |
| Saved data | 保存資料 (PlayStation) | 保存資料 | — | PS |
| Load Game | 讀取遊戲 / 載入遊戲 | — | — | WES |
| Continue / Back to Game | 繼續 / 繼續遊戲 | 繼續遊戲 | 回到游戏 | STEAM, MC |
| Quit Game | 離開遊戲 (Wesnoth 退出遊戲) | 離開遊戲 | 退出游戏 | MC, WES |
| Back to Title Screen | 返回標題畫面 | 返回主畫面 | 返回到标题屏幕 | MC |
| Game Menu | 遊戲目錄 | 遊戲選單 | 游戏菜单 | MC |
| Controls | 按鍵設定 | 按鍵設定 | 按键控制 | MC |
| Mouse / Fullscreen | 滑鼠 / 全螢幕 | same | 鼠标 / 全屏 | MC |
| Graphics / Video settings | 畫質 / 顯示設定 | 畫面質素 / 顯示設定 | 图像品质 / 视频设置 | MC |
| Screenshot | 螢幕擷圖, 擷取螢幕畫面 | 擷取螢幕畫面 | 截图 | STEAM, MC |
| Achievements | 成就 | — | — | STEAM |
| Inventory | 物品欄 | 物品欄 | 物品栏 | MC |
| Max Health / HP | 最高生命值 / 生命值 | 最大生命值 | 最大生命值 | MC, WES |
| XP / Level | 經驗值 / 等級 | — | — | WES |
| Attack / Damage | 攻擊 / 傷害 | 攻擊 | 攻击 | WES, MC |
| Armor | 盔甲 | 護甲值 | 护甲值 | MC |
| Abilities / Traits | 技能 / 特質 | — | — | WES |
| Difficulty / Easy / Hard | 難易度 (MC), 難度 (WES) / 簡單 / 困難 | 難易度 | 难度 | MC, WES |
| Zombie | 殭屍 | 喪屍 | 僵尸 | MC |
| Hotkeys / Preferences | 快速鍵 / 偏好設定 | — | — | WES |
| Software / Video / Network | 軟體 / 影片 / 網路 | — | 软件 / 视频 / 网络 | STEAM |
| Folder / Default / Help | 資料夾 / 預設 / 說明 | — | 文件夹 / 默认 / 帮助 | STEAM |
| Program / Information | 程式 / 資訊 | — | 程序 / 信息 | MS-ZHT, MS-ZHS |
| Library / Workshop | 收藏庫 / 工作坊 | — | 库 / 创意工坊 | STEAM |
| Console / Controller | 主機 / 控制器 | 主機 | 控制器 | PS, STEAM |

Access keys in Taiwanese software: the letter in parentheses after the label, 結束(&T), 重播(&P) (MS-ZHT).

## Names and conversion
- Foreign place names have Taiwan forms recorded by NAER: Sydney 雪梨, New Zealand 紐西蘭, Bosnia 波士尼亞 (NAER).
- NF: use established translations for historical and mythical figures; transliterate otherwise.
- OpenCC presets: s2t, s2tw ("Taiwan Standard"), s2twp ("with Taiwan Phrases"), s2hk, t2tw, t2hk; dictionaries cover Mandarin vocabulary only; one-to-many conversions can be listed with --ambiguities; Apache-2.0 (OCC).

## Tabletop
- No official Traditional Chinese edition of D&D 5e rulebooks was found; the Wizards zh-Hant product page for the 2024 Player's Handbook lists the book's language as English (wpn.wizards.com/zh-Hant/products/2024-players-handbook). Use the terms from the Chinese edition of the game being patched or a series glossary.

## Not yet confirmed by a source checked here
Ability names and abbreviations (力量 敏捷 體質 智力 感知/睿知 魅力, 護甲等級, 法力/魔力 for MP, 豁免), mainland transliterations (悉尼, 新西兰), 網際網路 vs 互联网, how often Taiwanese games use 妳, 臺 vs 台 in game text, Hong Kong vocabulary beyond the Minecraft rows.
