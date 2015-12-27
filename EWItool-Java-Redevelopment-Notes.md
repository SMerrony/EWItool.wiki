These are just some random things I have come across whilst redeveloping EWItool in Java.  I might add more structure to these notes if they seem useful in the future.

## Java Issues 
### MIDI Events
It turns out that, despite the fact that the javax.sound.midi api provides **only** an event-driven interface, there is in fact an implicit MIDI-Listener thread created by the JVM (at least on Windows 10 with Java 8u66).  This has consequences.  I started out making quite heavy use of Observables, but changes fired by the MIDI event handler were in a different thread - this mean they could not make changes to the JavaFX GUI (which lives on its own thread).
## EWI Issues
### Patch Numbering (Double-check this)
The internal and user-exposed patch numbering differs!  To the EWI user patches are numbered from 0 to 99 inclusive.  Internally (and when saved via .syx files) the in-use patches are numbered from 1 to 100. 
 
    User Display  Internal Number
          0             100
          1              0
          2              1
                ...
         98              97
         99              98



