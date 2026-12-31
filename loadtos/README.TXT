LOADTOS 1.2 for the ST536 and STE536
by exxos - www.exxosforum.co.uk

What it does
  Starts another TOS 2.06 image from a file, so you can try a new build
  without programming a ROM. The ROM chips are not touched.

How to use it
  1. Take the TOS for your country from the roms folder, for example
     ST536_TOS_1.17_UK.bin. Not one from roms_byteswapped, and not one
     for the 68000.
  2. Rename it to TOS.IMG and put it in one folder with LOADTOS.TTP, on
     the hard disk or on a floppy.
  3. Start LOADTOS.TTP and leave the line empty.
  4. It asks which half of the file: press 1, that is TOS. It does not
     start EmuTOS.
  5. It says which build it is and whether the file is all right.
     Press Y to start it.
  6. The start-up screen has to show the new build number.

To get the TOS in your ROM back
  Press reset. With older firmware that may not be enough, then switch
  off for ten seconds or more.

If the old build number comes up again
  Nothing is wrong, but please tell me which firmware you have.

The blitter stays off
  Blitter is grey in the Options menu while a loaded TOS runs, so
  benchmark results can be lower than with the same TOS in the ROM.

It only runs on an ST536 or STE536. It checks the machine and the file
before it changes anything, and stops with a message if something is not
right. If the screen turns red and stays red, switch off.

Use at your own risk, there is no warranty. It has run on my own STE536
and in an emulator, not on other boards yet. If you try it, please let
me know how it goes on www.exxosforum.co.uk.

Private, non-commercial use only. The full terms are in LICENSE.TXT.
