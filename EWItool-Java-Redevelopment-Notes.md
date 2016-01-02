These are just some random things I have come across whilst redeveloping EWItool in Java.  I might add more structure to these notes if they seem useful in the future.

## Java Issues 
### MIDI Events
It turns out that, despite the fact that the javax.sound.midi api provides **only** an event-driven interface (you cannot simply wait/pend on a MIDI message arriving), there is in fact an _implicit MIDI-Listener thread_ created by the JVM (at least on Windows 10 with Java 8u66).  This has consequences:  I started out making quite heavy use of java Observables, but changes fired by the MIDI event handler turned out to be in a different thread - this mean they could not make changes to the JavaFX GUI (which lives on its own thread).  I cannot find any reference to the MIDI listener thread in the Oracle documentation; I suppose it did not matter so much with Swing, but it does with JavaFX.  As a side note: don't overdo the use of Observables - that way lies madness and unpredictable code behaviour!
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



