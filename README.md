# ST536 TOS

ROM images for my ST536 and STE536 68030 accelerators: TOS 2.06 patched for these boards, and EmuTOS, both in one ROM. ROM images, and a small program to try them out without programming a ROM. No source code.

By exxos - [exxosforum.co.uk](https://www.exxosforum.co.uk)

## Which file

Current build: **1.23**, 2 January 2027. What changed in every build is in [CHANGELOG.md](CHANGELOG.md).

**1.23 has only been tested in an emulator so far.** If you would rather have one which has already run on my own STE536, take 1.19. It is in the same folders, with 1.19 in the file names.

| File in roms | First half | Second half |
|---|---|---|
| ST536_TOS_1.23_UK.bin | TOS 2.06, UK | EmuTOS 1.4, UK |
| ST536_TOS_1.23_US.bin | TOS 2.06, US | EmuTOS 1.4, US |
| ST536_TOS_1.23_DE.bin | TOS 2.06, German | EmuTOS 1.4, German |
| ST536_TOS_1.23_FR.bin | TOS 2.06, French | EmuTOS 1.4, French |
| ST536_TOS_1.23_ES.bin | TOS 2.06, Spanish | EmuTOS 1.4, Spanish |
| ST536_TOS_1.23_IT.bin | TOS 2.06, Italian | EmuTOS 1.4, Italian |
| ST536_TOS_1.23_SE.bin | TOS 2.06, Swedish | EmuTOS 1.4, Swedish |
| ST536_TOS_1.23_SG.bin | TOS 2.06, Swiss German | EmuTOS 1.4, Swiss German |
| ST536_TOS_1.23_SF.bin | TOS 2.06, Swiss French | EmuTOS 1.4, French (there is no Swiss French EmuTOS, so its keyboard is the French one) |

**Previous builds: 1.19 and 1.17.** They are still here for now, in the same folders.

## Fitting it

- Each file is 512K, for one 27C4096 EPROM.
- **Check the byte order before you burn it.** There are two kinds of file, and which one is right depends on your EPROM programmer. The files in the roms folder start with the bytes 60 2E. The ones in roms_byteswapped have the same contents with every pair of bytes swapped, so they start with 2E 60. My programmer needs the swapped ones.
- To find out: read the TOS ROM which is in the board now with your programmer and look at the first two bytes it shows. If they are 2E 60, take a file from roms_byteswapped. If they are 60 2E, take one from roms. With the wrong kind the computer does not start, and a one-time EPROM can't be used again.
- The checksums are in MD5SUMS.TXT.
- The ROM header on the board picks which half starts: BANK 0 is TOS 2.06, BANK 1 is EmuTOS.
- **For the ST536 and STE536 only.** The TOS half does not run on a 68000. For that there is a separate ROM, see below.
- With the current firmware there is nothing to put in the AUTO folder. Older programs such as MAPROM, FASTROM, CACHEROM and BLTFIX are not needed.
- Keep your old EPROM, so you can always go back.

## Try it first, without programming a ROM

LOADTOS in the [loadtos](loadtos) folder starts a TOS from a file, on an ST536 or STE536. The ROM chips are not touched, and a reset, or switching off, brings your own TOS back.

- Take the TOS for your country from the roms folder, rename it to TOS.IMG and put it in one folder with LOADTOS.TTP.
- Start LOADTOS.TTP with an empty line, press 1 for the TOS half and then Y.
- It does not start EmuTOS, and the blitter stays off while a loaded TOS runs.
- It has run on my own STE536 and in an emulator, not on other boards yet. More is in [README.TXT](loadtos/README.TXT).

## Experimental: a ROM for the 68000

The roms_68000_experimental folder has the same TOS made to run on a plain 68000 as well. Caches, TT-RAM and the ROM copy are left out there, everything else is the same.

**It has only been tested in an emulator** (ST, STE and Mega STE with a 68000). It has not been on a real machine yet, so if you try one, please let me know how it goes. On an ST or STFM it needs a board for TOS 2.06, like any other TOS 2.06.

| Files | For |
|---|---|
| ST536_TOS_1.23_68000_xx.bin | one 27C4096, with EmuTOS in the second half |
| ST536_TOS_1.23_68000_xx_SWAPPED.bin | the same with the bytes swapped |
| two_chips/ST536_TOS_1.23_68000_xx_HI.bin and _LO.bin | two 8 bit ROMs of 128K each, TOS only. HI has the even bytes (D8 to D15), LO the odd ones (D0 to D7) |

If you already have a 68000 ROM of build 1.17 or older, please take a newer one. The old ones draw small text slower than they should on a machine with a blitter. On a Mega STE, please take 1.23: the older ones can't use its high density drive, and they switch its Serial 2 socket over to LAN.

If you have an ST536 or STE536, use the normal ROM instead.

## Read this first

**Use at your own risk.** It works for me, but it may not work for everyone. There is no warranty of any kind.

Builds 1.10, 1.16, 1.17 and 1.19 of the UK TOS have run on my own STE536, the last three only for a quick test so far (1 January 2027). Build 1.23, the other builds, the other languages and the EmuTOS half have only been tested in an emulator. If you try one of them, please let me know how it goes on [exxosforum.co.uk](https://www.exxosforum.co.uk).

**Licence.** My own work in it is for private, non-commercial use only: free to share unchanged with the credit kept, nothing to be sold, no reverse engineering. The full terms are in [LICENSE.TXT](LICENSE.TXT).

TOS 2.06 is copyright Atari Corporation. EmuTOS is copyright the EmuTOS development team and free software under the GNU General Public License, version 2: its licence and its complete source code (version 1.4, unchanged) are in the emutos folder, and its home is [emutos.sourceforge.io](https://emutos.sourceforge.io).
