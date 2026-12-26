# Injection methods

Titles in parentheses are games where the technique was used in Japanese localization work; the techniques transfer to Traditional Chinese, which has the same double-byte and glyph-count problems.

Chinese text usually takes fewer characters than English but twice the bytes per character in Big5 or a custom double-byte code (three in UTF-8). In-place replacement works for most short strings; check byte limits, not character counts.

## Method priority
1. **Override without a DLL** (top priority). Use an override path the game already reads.
   - DA:O's override folder
   - Infinity EE's `lang/<locale>` (the Japanese patch used `lang/ja_JP`; a Chinese patch uses a Chinese locale folder or a free slot) and override, WeiDU mods (for EET, add a row to compatibility.tbl)
   - UE3's `Localization\<LANG>` folder (the Japanese patch used `JPN`)
   - HoMM6's numbered Data23.orc (combined with msimg32.dll)
   - HoMM5's pak priority
   - Caution: overrides work per file, so missing IDs come out blank. Ship complete files, English included. If a same-name file exists in the user folder, it hides the game's file entirely (HoMM7).
2. **File redirection through a proxy DLL**
   - Hook CreateFileA/W (IAT), FindFirstFile and fopen.
   - Have the game read rebuilt, translated files from `%TEMP%` or `%LOCALAPPDATA%\<abbrev>_ZH`.
   - Include size and mtime in the cache key.
   - Use a different cache folder name for each title. When UFO and TFTD shared one, each deleted the other's cache.
3. **Replacement at load time**
   - Targets are loader functions: the mes loader (Arcanum), table loading (HoMM4 identifies tables by an FNV of the first 2 lines), memcpy (SpellForce), ReadString (HoMM3), GetString (Hexplore).
4. **Replacement at draw time**
   - Replace the font/drawing functions and look up the translation in a table by `FNV(English text)`. The DLL then needs no English text.
   - On a miss, try in this order: %s/%d patterns → splitting into known fragments → `{0}` template matching (IVAN, Dredmor's combat messages).
   - Also translate the %s arguments of composed strings. Tell callers apart by return address (write per-caller translations in context.json).

## Choosing the proxy DLL
- **Pick a DLL that the exe or one of its dependent DLLs imports.** Candidates: winmm, version, dinput8, dinput, dsound, wsock32, msimg32, DWrite, wing32, opengl32.
- **DLLs that a compatibility shim loads from System32 first cannot be used.** AcGenral/apphelp preloads version.dll (HoMM3 switched to wsock32, W3 to winmm).
- **For DOSBox-based games, put winmm.dll in the DOSBox folder.**
- **Generate the exports from the real DLL and forward all of them.**
  - Use `gen_proxy.py`. winmm has 192 (194) exports, version has 17.
  - Create forwarders with `#pragma comment(linker,"/export:...")`.
  - Before release, try LoadLibrary of dinput.dll and similar with the proxy already loaded. When only 83 exports were forwarded, dinput.dll could not find mmioCreateChunk and users got an error.
- **Do not load XInput and the like in DllMain; load them lazily.**
- **Use MinHook for hooks.** Embed data as RCDATA (LZ4/LZNT1) or keep it in external files.

## DOSBox-based games
- **Embed the callback instruction `FE 38 nn` in the game code and handle it on the C side.**
  - Check the original bytes before writing. Avoid positions overlapping relocation words (`mz.py check`) and addresses that are jump targets.
  - Do not put it in an exit (pop/ret) shared by several functions. Instead, rewrite the return address to a trampoline at the entry (Ravenloft).
  - DOS4GW checks for "WATCOM" right after the entry jmp, so do not rewrite that jmp (HoMM2).
  - When emulating a push, use ES = PHYS_ES>>4. Reading Segs.val gave 0 (DragonStrike).
  - When returning from a hook, preserve the game's assumptions (B=0 and so on) (Dragon View).
- **Three ways to apply patches.**
  1. On fopen, return a patched copy.
  2. Intercept INT21 3D/3F/42/3E and serve a virtual file (Drakkhen).
  3. For a compressed exe, search conventional memory and patch on every fopen.
- **Read files with your own CRT.** Mixing in msvcrt's FILE* crashed DOSBox (HoMM2).
- **The DOSBox conf can also be swapped for a private copy via the fopen hook.** Useful for scaler adjustments and the like (MOO1, Wasteland).
- **Emulator applications.** A SNES ROM can be patched in memory (Dragon View). Another approach is a GL proxy that matches 8x8 glyphs and replaces them (Ultima II).

## Where to put strings inside the exe
- **Squeeze them in place.** There is a byte limit.
- **Relocate them to free space and rewrite every reference (fixups, push imm, `mov ax,imm; jmp`, far pointer pairs).**
  - Free-space candidates: unused error-message areas (Al-Qadim's EXE_RETARGET), 4KB carved from a free DOS MCB ("HFJP" etc.), scratch space right after the font, the area past an LE object's vsize.
  - Placing data before vsize clobbers the stack or BSS (HoMM1 froze on the loading screen).
  - If there is no free space, overwrite in place and restore it on the next call (DQK).
- **Watch for tail sharing and mid-string references.**
  - Tail-sharing examples: "MALE" = "FEMALE"+2, Black Knight→Knight, alignment letters at the end of class names, fopen's mode "r" shared with the end of a string.
  - Mid-string reference example: '@R@Digging…'
  - In Big5, a relocated string whose last hanzi has a 0x5C trail byte can break escape-aware readers; check the bytes, not the characters.
  - Relocate those with individual keys (MM3's `P.<slot>`). Have a script that checks whether pointers in multiple tables overlap (`mm3_slots.py`).
- **Rewrite every entry of a fixed-length table in place.** Repointing only the first pointer makes the remaining entries read other memory (Avernum).
- **Padding an in-place translation with 0s breaks records that are walked sequentially.** Do not put extra 0s after any string except the last (HotL).
- **Replace literals only at sites whose instruction types are on a whitelist** (Eschalon 2).
- **Enlarge buffers / preserve sizes.**
  - Enlarge the malloc size of decode buffers (Al-Qadim 0x12c→0x800).
  - Pad where the original size must be kept (intro, GFF frames).

## Rebuilding resources and images
- **Text baked into images.** If you can decode the format and draw with a free font, redraw it. If not, leave it in English and say so on the page.
- **Always keep trailing data after the palette (click masks and the like).** Discarding it broke clicks on the world map (Arena).
- **Frame 1 of a button is often a full image, not a diff.** Re-encode in the same format as the original. If you change the size, fix w,h in the header too (MOO2's LBX).
- **Do not replace files that do not fit the original size.** Point the DAT entry table at a virtual region past EOF instead (LEGO LOTR).
- **Hook the listing function to inject a virtual file.** Name it zz~zh.pk3 so it wins the sort order (RTCW used zz~jp.pk3).
- **Inventory every entry to avoid untranslated images** (MOO2's LBX).
- **After building an atlas, decode the output and compare it with the original.** New glyphs had spilled into the original glyph area (LEGO LOTR). Also check the texture size limit (LEGO SW had a fixed 2MB, patched to 16MB).

## Engine-specific runtime hooks
- **Mono**: load a C# DLL on the first mono_runtime_invoke, and detour JIT-compiled methods from C# (Fallout Shelter).
- **IL2CPP**: hook BuildLookup after il2cpp_init. It crashes unless you use gc_disable and write barriers (W3).
- **Electron**: swap package.json from version.dll so a custom main is loaded, and serve files with protocol.interceptFileProtocol (Emerald Woods).
- **UE1**: redirect the .int files. Wrap GlobalSetProperty and the string constants in GNatives (Enforcer).
- **UE3**: hook GetCommandLineW to append `-LANGUAGE=<LANG>` (HoMM7 used JPN).
- **NOP out language-check branches by byte pattern** (HoMM6's 0x409 skip).
- **When rewriting tables in memory, write them before the objects are constructed** (Mystara).
- **CreateFile hooks do not work with PhysicsFS-based games.** Hook XML_Parse and PHYSFS_mount (Dredmor).
- **id Tech 3 x64**: hook SDL_LoadFunction (RealRTCW).

## Version-tolerant injection (Harmony / C#)
- **Find patch targets by search.** Do not hard-code them by parameter type order (Caves of Qud's Hooks.cs).
  - Look types up by full name; if not found, search the game assemblies by simple name. This survives namespace moves. If a method is not found, also search nested types (Origin.Loader etc.).
  - Collect methods by candidate names. From the patch method's parameters (names, positional `__0` etc., types, ref, `__instance`, `__result`), work out what the target must provide, and apply only to matching candidates.
  - Receive patch parameters by position `__0`, not by name. Receive types as a common base (`IReadOnlyList<string>`, `object`). One build then accepted both 2.0.211's `string[]`/`List<string>` and 2.0.213's `IReadOnlyList<string>`.
  - Log at startup which patch hit which method and which were not found. Try patches for types that exist only in some versions only when the type is present.
- **Verify that one DLL supports multiple versions.** Copy each version's Managed folder to ref/<version> and compile against each. From `ilspycmd --ilcode` output, extract only the member-reference lines (call/callvirt/newobj/ldfld …) and compare them (tools/compat_check.py). If they match, the DLL calls the same functions on both versions. Where they differ, switch to reflection (Compat.cs).
- **Names can collide with the game's extension methods.** `string[].Contains` resolved to a ZString extension when referencing the newer version, and compilation failed. Use `Array.IndexOf`.
- **If there is an official translation entry point, feed your translations there.** CoQ 2.0.213's `XRL.Language.Strings.TryGetString(Context, ID, out Result)` puts the ID (the English template) in Result and returns false on a miss. In a postfix, look up the translation table, replace Result, and set `__result = true`. Conversations use the result only when it is true. Do not use partial translations (translating part of a line) here: the fragment "There" crept in and got mixed into the intro text.
  - Learn from the official example files (the ▶ marks in ExampleLanguage/*.example.xml) which attributes should be translated (tag, part, attribute), apply those rules to all the data, and extract. Pick up places not covered by the examples (in CoQ, the Origins intro text <p>) separately.

## Movie subtitles
- **Hook targets.**
  - Bink: hook BinkOpen, BinkCopyToBuffer and BinkClose via the IAT (FoT, SpellForce, KOTOR, TFTD).
  - Smacker: SmackToBuffer, SmackDoFrame (HoMM3, DeathKeep).
  - DirectShow/WMV: find the vtable via RTTI and draw in DoRenderSample (Divinity II).
  - Audio-triggered: hook the playback function by name hash (RTCW, the DM voice in Fantasy Empires).
- **Restore the subtitle band's pixels from a saved copy before drawing each frame.** This handles delta decoding and designs that alternate between 2 buffers. Measure how the game copies the previous frame before designing this (DeathKeep).
- **Identify movies by name, or by width, height and frame count.** When stretched to full screen, correct for the stretch ratio (SpellForce).
- **For burned-in subtitles, erase the band and draw over it.** Detect them with movie_cards.py (KOTOR).
- **GL contexts and textures may be recreated around movies.** Verify the recreation path with a test that forces the loss deliberately (KJP_SIMLOSS).
- **Subtitles were turned off under HD Mod.** Hooking froze the logo video (HoMM3).
- **First find out which videos contain speech** (HoMM3: 2 out of about 240).
- For the transcription procedure, see translation.md.
- **Burn Bink subtitles right after the frame is copied.** Bink updates only changed areas, so save the pixels under the subtitle and put them back before the next frame (Escape from Monkey Island). If the copy itself is partial, request a full copy with the copy flag of that Bink version (The Longest Journey).
- **Look for the game's own subtitle path first.** Some games draw subtitles only when a setting is on, or only when the text language differs from the voice language (X2). If both your subtitles and the game's can appear, hide yours when the game's text arrives (X3).
- **Skipping a movie may bypass the stop function.** Subtitles then stay on the main menu. Clear them on skip input and on the next scene as well (Two Worlds, X3).
- **Voice without text.** Transcribe it, translate it, and start the subtitle from the playback call, using the sound's file name and length (Return to Krondor, Arx Fatalis, Battlestations: Midway).
- **Burned-in captions can move between top and bottom.** Scan extracted frames for the caption colour, then confirm each hit by eye; fire and red scenes give false hits (Gothic 3: Forsaken Gods).
- **Dialogue choices and "use A with B" sentences may not go through the dialogue path.** Seeing one translated line is not enough; look at each kind on screen (Monkey Island 1 and 3).

## Search-based hooks for native executables
- **Hold no fixed addresses.** At startup, search the code section for masked byte patterns generated from one known build (a `mksig.py` that writes `sigs.h`). Patterns made only from the Steam build also worked on the GOG build (Eschalon: Book I).
  - Use the shortest pattern that is unique. Mask the rel32 of call/jmp/jcc, RIP-relative disp32, and immediates that point into the image. Use a hit only when there is exactly one.
  - Find data through an instruction that reads it: end of the instruction + disp.
  - capstone reports disp_size 2 for instructions with a 66 prefix. A RIP-relative disp is always 4 bytes; decide by the base register, not by disp_size.
  - Small functions with no unique pattern can be reached from a call site inside a function that has one, or from a method table.
- **Names are stronger than patterns.** If the game exports its functions or imports the ones you need, hook by export name or import name (Gothic 3, Rune Classic). For imports by ordinal, look the name up in the export table of that DLL (Gothic).
- **Find exe strings by their content**, and find references with one pass over the code. A bare "mod=00 rm=101" test gives chance hits (`jne +5` followed by 4 bytes); also check that the opcode takes a memory operand. Replace only when the kinds and number of references match the table made from the known build; otherwise leave that string untranslated (Queen's Wish).
- **Packed or encrypted executables**: make the patterns from a memory dump of the running game, and install the hooks after unpacking, for example when the first data file is opened or at the first Direct3D call (SpellForce 2, Battlestations: Midway).
- **Log which patterns were found**, and skip only the feature that depends on a missing one.
- **Test the search itself**: an environment variable in the test build that ignores every hint, then compare the results with the known addresses.

## Living with compatibility layers, renderers and mods
- **A compatibility entry can make Windows load the System32 copy of your proxy first**, and the patch is silently ignored. Mod loaders add such entries to the registry (AppCompatFlags\Layers). winmm is affected; wsock32 worked (Gothic II with Union, the original Quake II).
- **When you change the proxy's file name in an update**, prevent double initialization if the old file is still there, and tell players to delete it.
- **Replacement renderers may overwrite the draw function after you hook it.** Detect it and chain again. They may also scale each piece of text separately, so pieces placed by x offset overlap; draw from the start of the line instead (Gothic II with the D3D11 renderer).
- **Other tools use the same DLL names.** dgVoodoo, for example, also has a WinMM.dll. Mention the conflict in the readme.
- **Games that check their own code**: do not rewrite code. Use the import table, data, or the game's own file override, and tell players to remove the patch for online play (Quake III, Sniper Elite V2).

## Archives, caches and loaders
- **Point the archive's directory at a virtual area past EOF** and serve it in the ReadFile hook; fix the directory's CRC in memory if there is one (Dreamfall, ArcaniA). The game's files stay untouched.
- **Use the official language folder if there is one**, redirected to your own folder (Democracy 3, X2).
- **Text loaders can fail silently above a size.** One parser returned empty strings when a text file held too much two-byte text. Leave the file as it is and replace at the getter (Queen's Wish 2).
- **Repacking moves offsets, and offsets hide in command arguments.** For each command type, count how often its argument equals the start of a record; a high rate means it is a file position (Betrayal at Krondor).
- **Data after a relocation table may be dropped after loading.** Insert longer strings before the table and shift it, instead of appending (Quest for Glory, SCI1.1).
- **Classes loaded before your DLL keep copies of inherited default text** (Unreal Engine 1). Set them again, and keep a draw-time entry as a safety net (Rune Classic).
- **Inline copies use the length of the source string.** Check comparisons and copies that hold the original length, or the translation is cut (Geneforge 4).
- **When you can rebuild from source**, wrap the call sites in a `Tr()` function. Replacing literals automatically breaks `std::string` and `char[]` initializers, whose lengths are fixed at compile time (Orion2 Re).
- **Do not hook an invalid table entry.** Keep the loop over the hook table separate from signatures that are only looked up, or it reads past the end (Capitalism II).
