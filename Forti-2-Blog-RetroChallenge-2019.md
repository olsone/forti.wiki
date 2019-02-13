# The FORTI-2 Wiki

## What is FORTI?

FORTI was a sound card for the TI-99/4A, brought to market by Leon Weiss in 1984. It adds 4 SN76489 chips to the TI-99/4A's one, providing 12 voices. The software was written in TI FORTH, and had an interesting text-based music compiling language that made good use of the FORTH language. It used ADSR volume envelopes to create timbres, and used the periodic noise for bass notes and white noise for percussion.

FORTI-2 will recreate a FORTI peripheral with an FPGA software synthesizer, using the SN76489 interface for compatibility, but playing sounds from wavetables. It will support at least 12 voices. The software will implement the language in the FORTI user manual, plus many improvements. The synthesizer setup will persist and be usable/configurable from other TI-99/4A software.

## Blog entries for RetroChallenge 2019.


### Upcoming Topics

[Mar 1. Why FORTI-2?](https://github.com/olsone/forti/wiki/Why-FORTI-2)
What's so neat about it? Play some 1984 music. Need youtube channel to go with it.

[Mar 2. The Hardware Platform](https://github.com/olsone/forti/wiki/The-hardware-platform)
FORTI-2 is built on my IceTea project, which uses BlackIceII FPGA and my interface board SweetTea.


Mar 3. History of FORTI card from 1984.

Design. Design decisions from the past.

Synthesizer. What the synthesizer does initially. What is needs to have added.

Composing system. Lots of work to do on the "conductor". Lots of features to add to voicelines.

Music: why electronic music sucks (no feeling) and why aiming at the "minimum viable product" contributes.

Forth interrupts. Have to make the connection from TI FORTH to swapFORTH.

Forth debugger. Using swapFORTH console to debug what's going on in FORTI.

MIDI. Adding a MIDI port (stretch goal)

Adding a DSR with BASIC subprograms.

Writing a DSR mostly in swapFORTH (outside the scope, but necessary to provide a FAT32 file storage peripheral.)

Daisy chaining with TiPI. Will this just work? I hope so.