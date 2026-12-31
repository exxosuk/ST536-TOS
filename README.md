# ST536 TOS

ROM images for my ST536 and STE536 68030 accelerators: TOS 2.06 patched for these boards, and EmuTOS, both in one ROM. ROM images only, no source code.

By exxos - [exxosforum.co.uk](https://www.exxosforum.co.uk)

## Which file

Current build: **1.15**, 31 December 2026. What changed in every build is in [CHANGELOG.md](CHANGELOG.md).

| File in roms | First half | Second half |
|---|---|---|
| ST536_TOS_1.15_UK.bin | TOS 2.06, UK | EmuTOS 1.4, UK |
| ST536_TOS_1.15_US.bin | TOS 2.06, US | EmuTOS 1.4, US |
| ST536_TOS_1.15_DE.bin | TOS 2.06, German | EmuTOS 1.4, German |
| ST536_TOS_1.15_FR.bin | TOS 2.06, French | EmuTOS 1.4, French |
| ST536_TOS_1.15_ES.bin | TOS 2.06, Spanish | EmuTOS 1.4, Spanish |
| ST536_TOS_1.15_IT.bin | TOS 2.06, Italian | EmuTOS 1.4, Italian |
| ST536_TOS_1.15_SE.bin | TOS 2.06, Swedish | EmuTOS 1.4, Swedish |
| ST536_TOS_1.15_SG.bin | TOS 2.06, Swiss German | EmuTOS 1.4, Swiss German |
| ST536_TOS_1.15_SF.bin | TOS 2.06, Swiss French | EmuTOS 1.4, French (there is no Swiss French EmuTOS, so its keyboard is the French one) |

**Previous build: 1.14.** It is still here for now, in the same folders, with 1.14 in the file names. 1.15 has no new features and works the same as 1.14, it just has more room free in the ROM for later. If you have 1.14 already, there is no need to change.

## Fitting it

- Each file is 512K, for one 27C4096 EPROM.
- Some programmers need the bytes swapped. For those there are the same ROMs in the roms_byteswapped folder. The normal files start with the bytes 60 2E, the swapped ones with 2E 60. If the ROM does not start at all, try the other one.
- The checksums are in MD5SUMS.TXT.
- The ROM header on the board picks which half starts: BANK 0 is TOS 2.06, BANK 1 is EmuTOS.
- **For the ST536 and STE536 only.** The TOS half does not run on a 68000. For that there is a separate ROM, see below.
- With the current firmware there is nothing to put in the AUTO folder. Older programs such as MAPROM, FASTROM, CACHEROM and BLTFIX are not needed.
- Keep your old EPROM, so you can always go back.

## Experimental: a ROM for the 68000

The roms_68000_experimental folder has the same TOS made to run on a plain 68000 as well. Caches, TT-RAM and the ROM copy are left out there, everything else is the same.

**It has only been tested in an emulator** (ST, STE and Mega STE with a 68000). It has not been on a real machine yet, so if you try one, please let me know how it goes. On an ST or STFM it needs a board for TOS 2.06, like any other TOS 2.06.

| Files | For |
|---|---|
| ST536_TOS_1.15_68000_xx.bin | one 27C4096, with EmuTOS in the second half |
| ST536_TOS_1.15_68000_xx_SWAPPED.bin | the same with the bytes swapped |
| two_chips/ST536_TOS_1.15_68000_xx_HI.bin and _LO.bin | two 8 bit ROMs of 128K each, TOS only. HI has the even bytes (D8 to D15), LO the odd ones (D0 to D7) |

If you have an ST536 or STE536, use the normal ROM instead.

## Read this first

**Use at your own risk.** It works for me, but it may not work for everyone. There is no warranty of any kind.

Build 1.10 of the UK TOS runs on my own STE536 (29 December 2026). Builds 1.11 to 1.15 have been tested in an emulator so far, as have the other languages and the EmuTOS half. If you try one of them, please let me know how it goes on [exxosforum.co.uk](https://www.exxosforum.co.uk).

**Licence.** My own work in it is for private, non-commercial use only: free to share unchanged with the credit kept, nothing to be sold, no reverse engineering. The full terms are in [LICENSE.TXT](LICENSE.TXT).

TOS 2.06 is copyright Atari Corporation. EmuTOS is copyright the EmuTOS development team and free software under the GNU General Public License, version 2: its licence and its complete source code (version 1.4, unchanged) are in the emutos folder, and its home is [emutos.sourceforge.io](https://emutos.sourceforge.io).
