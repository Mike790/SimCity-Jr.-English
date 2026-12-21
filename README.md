# SimCity Jr. English translation

An English fan translation of **SimCity Jr.** for the Super Famicom. Beta 4 translates the town editor, construction menus, resident profiles, TV reports, scenarios, mini-games and more.

**[Download Beta 4 (ZIP)](https://github.com/Mike790/SimCity-Jr.-English/raw/refs/heads/main/SimCity-Jr-English-Beta4.zip)** The ZIP includes a BPS patch and instructions. Supply your own copy of the Japanese game.

## Apply the patch

1. Extract the ZIP and open a BPS-compatible patcher.
2. Select your unmodified, headerless `SimCity Jr. (Japan).sfc` and `SimCity-Jr-English-Beta4.bps`.
3. Save the result as a new SFC file. Always patch the original Japanese game, even when upgrading.

| File | Size | CRC32 |
| --- | ---: | --- |
| Japanese original | 2,097,152 bytes | `03503A0B` |
| English Beta 4 | 2,097,152 bytes | `7D092D1F` |

## What's new in Beta 4

- Fixed scrambled letters in 48 building notes, including City Hall and Police.
- Adjusted how the game draws longer lines in scenario briefings, awards, resident messages and news reports. The English wording is unchanged.
- Checked all 284 building notes and 71 titles in Snes9x. Both reported fixes were also verified in bsnes.

[Previous release (Beta 3)](https://github.com/Mike790/SimCity-Jr.-English/releases/tag/beta-3)

## Compatibility

The patch preserves FastROM HiROM mapping, 32 KiB of battery-backed SRAM and the original ROM size. Saving and loading were tested in Snes9x and bsnes. **Physical console testing is still pending.** Some rare scenes may contain Japanese text or layout issues. The name keyboard retains optional Japanese characters.

Back up your battery save before upgrading. Boot the patched game normally and choose **Free Play → Continue**. Older emulator save states can retain outdated graphics.

Please report any untranslated text or display bugs in [Issues](https://github.com/Mike790/SimCity-Jr.-English/issues). Include a screenshot, how to reach the screen and your console or emulator details. Please leave ROM files out of reports.
