# ST536 TOS

ROM images for my ST536 and STE536 68030 accelerators: TOS 2.06 patched for these boards, and EmuTOS, both in one ROM. ROM images only, no source code.

By exxos - [exxosforum.co.uk](https://www.exxosforum.co.uk)

## Which file

Current build: **1.11**, 29 December 2026. What changed in every build is in [CHANGELOG.md](CHANGELOG.md).

| File in roms | First half | Second half |
|---|---|---|
| ST536_TOS_1.11_UK.bin | TOS 2.06, UK | EmuTOS 1.4, UK |
| ST536_TOS_1.11_US.bin | TOS 2.06, US | EmuTOS 1.4, US |
| ST536_TOS_1.11_DE.bin | TOS 2.06, German | EmuTOS 1.4, German |
| ST536_TOS_1.11_FR.bin | TOS 2.06, French | EmuTOS 1.4, French |
| ST536_TOS_1.11_ES.bin | TOS 2.06, Spanish | EmuTOS 1.4, Spanish |
| ST536_TOS_1.11_IT.bin | TOS 2.06, Italian | EmuTOS 1.4, Italian |
| ST536_TOS_1.11_SE.bin | TOS 2.06, Swedish | EmuTOS 1.4, Swedish |
| ST536_TOS_1.11_SG.bin | TOS 2.06, Swiss German | EmuTOS 1.4, Swiss German |
| ST536_TOS_1.11_SF.bin | TOS 2.06, Swiss French | EmuTOS 1.4, French (there is no Swiss French EmuTOS, so its keyboard is the French one) |

## Fitting it

- Each file is 512K, for one 27C4096 EPROM.
- Some programmers need the bytes swapped. For those there are the same ROMs in the roms_byteswapped folder. The normal files start with the bytes 60 2E, the swapped ones with 2E 60. If the ROM does not start at all, try the other one.
- The checksums are in MD5SUMS.TXT.
- The ROM header on the board picks which half starts: BANK 0 is TOS 2.06, BANK 1 is EmuTOS.
- **For the ST536 and STE536 only.** The TOS half does not run on a 68000.
- With the current firmware there is nothing to put in the AUTO folder. Older programs such as MAPROM, FASTROM, CACHEROM and BLTFIX are not needed.
- Keep your old EPROM, so you can always go back.

## Read this first

**Use at your own risk.** It works for me, but it may not work for everyone. There is no warranty of any kind.

Build 1.10 of the UK TOS runs on my own STE536 (29 December 2026). Build 1.11 only changes what is on the screen just after switching on, and has been tested in an emulator so far, as have the other languages and the EmuTOS half. If you try one of them, please let me know how it goes on [exxosforum.co.uk](https://www.exxosforum.co.uk).

**Licence.** My own work in it is for private, non-commercial use only: free to share unchanged with the credit kept, nothing to be sold, no reverse engineering. The full terms are in [LICENSE.TXT](LICENSE.TXT).

TOS 2.06 is copyright Atari Corporation. EmuTOS is copyright the EmuTOS development team and free software under the GNU General Public License, version 2: its licence and its complete source code (version 1.4, unchanged) are in the emutos folder, and its home is [emutos.sourceforge.io](https://emutos.sourceforge.io).
