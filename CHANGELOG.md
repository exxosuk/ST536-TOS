# Change log

Everything that changed in the ST536 TOS since the first version, newest build first. The build number is on the screen under the Atari logo (1.04 and later).

Times were measured in an emulator set up with the speeds of my own STE536 board, unless it says otherwise. Your machine will differ a bit.

## 1.23 - 2 January 2027

Build 1.22 was not published, its changes are in here. This one is about floppy drives which can do 1.44MB as well as 720K. It has only been tested in an emulator so far. If you only use 720K disks, it is the same as 1.21 until a disk gives an error.

Fixed, on a machine where this TOS does the switching between 720K and 1.44MB:

- A good 720K disk could come up as "may be damaged" after a single bad read, and it stayed like that until the drive had stopped.
- A 720K disk changed for a 1.44MB one, or the other way round, was not recognised while the drive was still turning.
- With a 720K disk in one drive and a 1.44MB disk in the other, going from one to the other could take over 2 seconds.

On every machine: after an error, the drive now finds the track again and checks it before the next try.

Fixed, on a Mega STE with the experimental ROM for the 68000:

- 1.44MB disks work in the Mega STE's own high density drive. Before this, only 720K disks could be read there.
- Using a floppy switched the Serial 2 socket over to the LAN socket. It doesn't do that any more.

Formatting a 1.44MB disk is the one thing I could not test, as the emulator can't do it.

1.21 is not here any more, as 1.23 takes its place. 1.19 and 1.17 are still here for now, in the same folders.

## 1.21 - 1 January 2027

Build 1.20 was not published, its changes are in here. This one is about floppies. It has only been tested in an emulator so far, with the times of a real drive.

Faster, and every sector is still checked:

| Double sided disk, seconds | 1.19 | 1.21 |
|---|---|---|
| ST536 and STE536, GEM Format | 95 | 67 |
| ST536 and STE536, copying a whole floppy to another in GEM | 111 | 98 |
| 8MHz STE with the 68000 ROM, GEM Format | 98 | 68 |
| 8MHz STE with the 68000 ROM, copying a whole floppy to another in GEM | 117 | 98 |

- Copying a single sided disk is quicker as well.
- High density disks take as long to copy as before.

Fixed:

- When Format found a bad sector, it marked the wrong part of the disk as bad. So the bad part was still used for files. Atari's TOS 2.06 does it as well. Now it marks the part where the bad sector really is.
- After the drive moves its head, Format and the whole disk copy always give it time to settle before anything is written. Before this, it depended on how long the computer took.

## 1.19 - 1 January 2027

Build 1.18 was not published, its changes are in here.

Faster:

- **Windows, dialog boxes and menus are drawn faster**, and programs that use GEM get answers from it sooner. It shows most with [EVDI](https://github.com/exxosuk/EVDI) loaded. GEMBench 7.19 with EVDI, in seconds:

| | 1.17 | 1.19 | Less time |
|---|---|---|---|
| ST536 and STE536, GEM Dialog Box | 1.265 | 0.955 | 25% |
| ST536 and STE536, GEM Window | 1.685 | 1.450 | 14% |
| 8MHz STE with the 68000 ROM, GEM Dialog Box | 4.385 | 3.010 | 31% |
| 8MHz STE with the 68000 ROM, GEM Window | 4.400 | 2.870 | 35% |

My own STE536 took 0.955 and 1.440 seconds with 1.19.

Changed:

- In Install Icon, the pictures go past at the same pace on every machine when you hold an arrow down. With a fast CPU they ran past too quickly to stop at the one you wanted. The other lists in the desktop that move while you hold an arrow do the same now.

Fixed, in the experimental ROM for the 68000 only:

- Small text was drawn slower than by Atari's TOS on a machine with a blitter. GEMBench Small Text on an 8MHz STE took 34.0 seconds, now it is 23.1 (Atari's TOS 2.06: 22.6).

## LOADTOS 1.2 - 31 December 2026

New here: a program that starts one of these TOS images from a file, so you can try a build before you program a ROM. It is in the loadtos folder.

## 1.17 - 31 December 2026

Fixed:

- **Dropping a file on a program starts the program again.** The icon of the program was not selected when you dragged a file over it, and letting go copied the file. That was a fault in my own builds, from 1.05 to 1.16. Atari's TOS 2.06 does it right.

New:

- **Desktop Configuration** shows the free ST-RAM and the free TT-RAM separately, in KB or MB, for example "Free: ST-RAM 3914 KB, TT-RAM 53.7 MB". Before it was one long number in bytes for both.
- **Desktop Info** shows the build number and its date.

Both are in all nine languages.

## 1.16 - 31 December 2026

Fixed:

- **Copying files with the keyboard mouse no longer asks for a new name.** Moving the mouse with Alternate and the arrow keys means that Alternate is held down, and holding Alternate while you drag a file also means copy and rename. So a file dragged that way always came up as "Copy and rename". It is just copied now. Atari's own TOS 2.06 has this problem as well.
  - Holding Alternate while you drag with a real mouse still means copy and rename, and Control still means move.
  - If you do want to rename a file while using the keyboard mouse: keep Insert held down, let go of Alternate and press it again, then let go of Insert.

Everything else is the same as in 1.15.

## 1.15 - 31 December 2026

No new features, and everything works the same as in 1.14.

- Old code, duplicate icons and duplicate texts that TOS 2.06 no longer needs are gone. That leaves about 1250 bytes more room in the ROM in every language, for later additions. No feature was removed.
- The desktop takes about 800 bytes less memory.

## 1.14 - 31 December 2026

Build 1.13 was not published, its changes are in here.

Changed:

- "Sort AUTO Folder" in the Options menu is now called **Boot Config**.
- A double click turns a program on or off. One click does nothing any more, that happened too easily when you only wanted to drag a name.
- Two buttons, Enable all and Disable all, in place of "All on/off".
- Turning programs on or off without changing the order is quicker, as nothing has to be moved for that.

New:

- Boot Config warns you when EVDI and MiNT are both on and EVDI comes after MiNT. EVDI has to load first.

Fixed:

- **A file can no longer end up empty when the power goes while it is being moved.** That could happen to one program in 1.12 if you switched off while Sort AUTO Folder was saving, and to any other program that moves files from one folder to another. TOS 1.62 does it as well. If the machine is switched off while Boot Config is saving, open Boot Config again and press Save, and everything is put back.
  After a power cut in the middle of a move, a file can show up in both folders. Do not delete one of the two: move it again, and TOS puts it right.
- When you dragged a name very quickly, the one next to it could move instead.

Some code that nothing used is gone, so there is a bit more room in the ROM. No feature was removed.

## 1.12 - 31 December 2026

New:

- **Sort AUTO Folder** in the Options menu. It shows the programs in the AUTO folder in the order they are started.
  - Drag a name to where it should be.
  - Click a name to turn it off or on. PRG becomes PRX and TOS becomes TOX, or back. "All on/off" does it for all of them.
  - Reload shows what is on the disk again, Save writes the changes, Cancel leaves everything as it was.
  - It works on any drive from A to P, in low, medium and high resolution. If there is already a file with the new name, it tells you and leaves both alone.
  - It is laid out like the old AUTOSORT program, so it should look familiar. The code is new.
- **An experimental ROM for the 68000**, in its own folder. Only tested in an emulator so far, see the [read-me](README.md).

Fixed:

- **French, Swiss French and Italian, builds 1.10 and 1.11:** opening the Options menu in low resolution wrote over a small part of the desktop's memory. If you use one of these languages, please update. The other languages, and medium and high resolution, were not affected.

There is about 2K less free memory than in 1.11, because of that fix.

## 1.11 - 29 December 2026

- Fixed: rubbish on the screen for a moment after switching on, before the green screen. The screen now stays white until then. On a monochrome monitor there can still be a very short flash.

Everything else is the same as 1.10.

## 1.10 - 29 December 2026

Measured on my STE536 with GEMBench 7 (640 x 200, blitter and caches on, no NVDI or other VDI), against the TOS I had in it before:

| Test | Before, seconds | 1.10, seconds | Speed |
|---|---|---|---|
| GEM Dialog Box | 6.060 | 3.200 | 189% |
| VDI Text | 5.725 | 0.435 | 1316% |
| VDI Text Effects | 7.775 | 5.765 | 135% |
| VDI Small Text | 8.340 | 5.135 | 162% |
| VDI Graphics | 9.565 | 8.395 | 114% |
| GEM Window | 5.095 | 3.075 | 166% |
| Blitting | 2.345 | 2.170 | 108% |
| VDI Scroll | 5.295 | 4.365 | 121% |
| Justified Text | 4.720 | 3.415 | 138% |
| VDI Enquire | 6.555 | 4.215 | 156% |

That makes 176% for the display tests together. The CPU and memory tests stay at 100%, TOS has nothing to do with those. The memory tests at the start are also quicker, and the desktop comes up a lot sooner.

New:

- **Program Flags** in the Options menu (or press P). Select a program, and set fast load, load into TT-RAM and memory from TT-RAM with three buttons. It works for several files one after the other. The file keeps its date.
- **All nine languages.** UK, US, German, French, Spanish, Italian, Swedish, Swiss German and Swiss French.
- **EmuTOS 1.4 is in the second half of the ROM**, in the same language.

Fixed:

- Options menu outside the UK ROM: the Blitter item had no text, and the text of the Cache item was written over another part of memory. Both items are now right in every language.
- Opening a floppy window always reads the disk again, and the other open windows of that drive are updated as well. Before, a floppy that had been changed on a PC could still show its old contents until you pressed Escape. Atari's TOS does that as well.
- Escape on a floppy window now updates the other windows of that drive too.
- Start-up messages: letters with accents were shown as question marks in German, French, Spanish and Swedish. Long lines were cut off in low resolution.

Removed:

- **The screen printout** ("Print Screen" and Alt-Help) for the Atari and Epson printers of the 80s, to make room for the new things. EmuTOS does not have it either. Its own list of functions says this about it: "useless - will not be implemented" (Prtblk, in doc/status.txt). Alt-Help itself still works for programs that use it to save a screenshot.
- A spare line in the UK Options menu which did nothing.

## 1.09 - 28 December 2026

- Fixed: floppy errors on an STE with the normal C025913-38 DMA chip.

## 1.08 - 26 December 2026

Faster with TT-RAM fitted (GemBench 6, blitter off, seconds):

| Test | 1.07 | 1.08 |
|---|---|---|
| GEM Dialog Box | 5.620 | 3.400 |
| VDI Text Effects | 13.370 | 6.615 |
| VDI Enquire | 6.845 | 4.455 |
| GEM Window | 5.100 | 4.065 |

- Programs no longer run slower depending on what was loaded before them.
- Fixed: the bell. A click beside a dialog box, or a program that rings the bell, made no sound and disturbed the floppy drive instead. All ST536 TOS builds before this one have that fault, Atari's own TOS 2.06 does not.
- Fixed: a program that asked for an impossible amount of memory could damage TOS's memory lists.

## 1.07 - 25 December 2026

- Copying lots of small files on the desktop is up to twice as fast (400 small files between two hard disk partitions: 16.3 to 7.6 seconds).
- The desktop says so and stops if files could not be written, instead of going on with the next one.

## 1.06 - 25 December 2026

- Fixed: the desktop sometimes came up in low resolution and not in the one that was saved. That is an old fault, Atari's own TOS 1.62 to 3.06 have it as well.
- The mouse pointer starts 3 pixels higher, so the Alternate and arrow keys land on the file names in the file selector.

## 1.05 - 25 December 2026

- Copying, moving and deleting on the desktop is about twice as fast, on floppies up to three times. It looks the same as before.

| 60 files, 365K | 1.04 | 1.05 |
|---|---|---|
| copy to another drive | 4.1 s | 1.9 s |
| move to another drive | 6.0 s | 2.9 s |
| delete | 1.5 s | 0.8 s |
| hard disk to floppy | 203 s | 65 s |
| floppy to hard disk | 52 s | 29 s |

- Safer: if the power goes or somebody presses reset during a copy, the files on the disk are not damaged any more.
- Fixed: a rare crash while the AUTO folder programs start.
- Fixed: renaming a file into a folder on a full disk could lose the file and crash the machine.
- Fixed: Undo stops a copy at the first press.

## 1.04 - 24 December 2026

- The build number is shown under the logo.
- The memory test is faster (measured on my STE536: 64MB of TT-RAM 14.5 to 11.6 seconds, 4MB of ST-RAM 7.3 to 6.9). It checks as much as before.

## 1.03 - 24 December 2026

- Plain text is drawn about six times as fast (GemBench 6 VDI Text: 3.725 to 0.510 seconds).

## 1.02 - 24 December 2026

- Small and justified text is drawn faster (GemBench 6 VDI Small Text, blitter off: 13.210 to 4.915 seconds).

## 1.01 - 24 December 2026

- The check of the ROM is done before anything is copied from it. A bad ROM stops there.

## 1.00 - 24 December 2026

- Much quicker start: from reset to the desktop with a floppy in, 4MB of ST-RAM and 64MB of TT-RAM, 75 seconds before and about 30 now.
- No long wait when no IDE drive is connected or no floppy is in.

## The first version - December 2026

Atari's TOS 2.06, patched for the ST536: 68030 support, ROM check and copy to TT-RAM at the start, test of the ST-RAM and the TT-RAM, cacheable ROM area, and Blitter and Cache items in the Options menu. This is the TOS.bin of 14 December 2026.
