These are just some random things I have come across whilst redeveloping EWItool in Java.  I might add more structure to these notes if they seem useful in the future.

## Java Issues 
### MIDI Events
It turns out that, despite the fact that the javax.sound.midi api exposes **only** an event-driven interface (you cannot simply wait/pend on a MIDI message arriving), there is in fact an _implicit MIDI-Listener thread_ created by the JVM (at least on Windows 10 with Java 8u66).  This has consequences:  I started out making quite heavy use of java Observables, but changes fired by the MIDI event handler turned out to be in a different thread - this mean they could not make changes to the JavaFX GUI (which lives on its own thread).  I cannot find any reference to the MIDI listener thread in the Oracle documentation; I suppose it did not matter so much with Swing, but it does with JavaFX.  As a side note: don't overdo the use of Observables - that way lies madness and unpredictable code behaviour!
### Java SysEx Messages
Sending and receiving do not seem to be symmetric.  For outbound messages you must supply the start-of-SysEx (0xf0) byte, but for inbound messages Java swallows the 0xf0 so you don't see it.  The end-of-SysEx (0xf7) is not supplied automatically - it must be the last byte of the message byte array.

## EWI Issues
### Patch Numbering (Double-check this!)
The internal and user-exposed patch numbering systems differ!  To the EWI operator patches are numbered from 0 to 99 inclusive.  Internally (and when saved via .syx files) the patches are numbered one less, with #99 being shown 
as patch #0 to the operator. 
 
    User Display  Internal Number
          0              99
          1               0
          2               1
                ...
         98              97
         99              98

## Progress
This is just a rough tracker to remind me how much is left to do to get the new version roughly on a par with the last-released Qt version (0.7b3)...

Last Updated: Jan 13, 2016

**Issues:**
* Stability of MIDI I/O: possible corruption of patch edit message sent to EWI.  Possibly fixed by reintroducing 250ms wait after SysEx send and, importantly, blocking sending of CCs as patch selection is changed.

**Done:**
* MIDI Ports Settings
* Fetch All Patches (from EWI)
* Status Bar and running status
* ScratchPad (Load, Clear, Delete, Rename, Hex view)
* Patch Set Library (Load, Copy to ScratchPad)
* EPX (Settings, Query, Delete (own patch!), Copy to ScratchPad)
* Current Patch Set (Load, Edit, Copy to ScratchPad, Replace from ScratchPad, Rename, Save to Library)
* Patch Editor (Live editing, change patch, Store to EWI, Revert, Copy to ScratchPad)
* Help/About menu items

**To Be Done:**
* Restart of MIDI (after port settings change)
* Tell user if MIDI ports busy at startup
* ScratchPad (Exchange, Export)
* Patch Set Library (Import .bnk and .sqs, Load into EWI, Delete)
* Current Patch Set (commiting changes to EWI)
* Patch Editor ('Processing' Menu[Generate Default/Random,Process, Merge)
* Key Patches
* Printing (only Current Patch Set?)
* Packaging


