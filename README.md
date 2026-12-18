# SimCity Jr. English translation

An English fan translation of **SimCity Jr.** for the Super Famicom. Beta 3 translates the town editor, construction menus, resident profiles, TV reports, scenarios, mini-games and more.

**[Download Beta 3 (ZIP)](https://github.com/Mike790/SimCity-Jr.-English/raw/refs/heads/main/SimCity-Jr-English-Beta3.zip)** The ZIP includes a BPS patch and instructions. Supply your own copy of the Japanese game.

## Apply the patch

1. Extract the ZIP and open a BPS-compatible patcher.
2. Select your unmodified, headerless `SimCity Jr. (Japan).sfc` and `SimCity-Jr-English-Beta3.bps`.
3. Save the result as a new SFC file. Always patch the original Japanese game, even when upgrading.

| File | Size | CRC32 |
| --- | ---: | --- |
| Japanese original | 2,097,152 bytes | `03503A0B` |
| English Beta 3 | 2,097,152 bytes | `F332C7BB` |

## What's new in Beta 3

- Fixed the unlocked Game Master title, Free Throws counter and record notices in all four mini-games.
- Translated Sound Test labels and a background sign.
- Clarified scenario goals and kept both award requirements visible.

## Compatibility

The patch preserves FastROM HiROM mapping, 32 KiB of battery-backed SRAM and the original ROM size. Saving and loading were tested in Snes9x and bsnes. **Physical console testing is still pending.** Some rare scenes may contain Japanese text or layout issues. The name keyboard retains optional Japanese characters.

Back up your battery save before upgrading. Boot the patched game normally and choose **Free Play → Continue**. Older emulator save states can retain outdated graphics.

Please report any untranslated text or display bugs in [Issues](https://github.com/Mike790/SimCity-Jr.-English/issues). Include a screenshot, how to reach the screen and your console or emulator details. Please leave ROM files out of reports.
