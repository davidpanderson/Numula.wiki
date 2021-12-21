This module defines the Note, Pedal, and NoteSet classes, which let you
create notes and write them to MIDI files.
It wraps the MIDIUtil module and adds a bit more functionality.

# class Note

    n = Note(time, dur, pitch, vol, tags=null)

Create a Note object, representing a note.  Parameters:

 * **time**: The note's start time in "score units"
in which 1 is the duration of a 4/4 measure;
i.e. a quarter note is 0.25.
The default tempo is 60 quarters per second.
 * **dur**: The note's duration (i.e. the time it sounds) in score units.
 * **pitch**: The note's pitch in the MIDI scale (0..127, 60 = middle C).
 * **vol**: The note's volume, 0..1
 * **tags**: An optional list of text "tags";
these can be used used by [nuance functions](https://github.com/davidpanderson/music/wiki/Nuance.py) to select groups of notes.

# class Pedal

   p = Pedal(time, dur, level=1, sostenuto=False)

Represents an application of the sustain or sostenuto pedal.
Parameters:

 * **time**: the time the pedal is depressed.
 * **dur**: the time the pedal remains depressed.
 * **level**: the level of sustain (0 to 1).  Specifies half-pedaling.
 * **sostenuto**: if set, simulate the sostenuto (middle) pedal.
  Notes that are sounding when the pedal is depressed
  continue to sound until the pedal is released.

# class NoteSet

Represents a set of notes, pedal applications, and measure boundaries.

    noteset.add(Note)

Add the given note to the set.

    noteset.done()

Call this when you're done adding things.

    noteset.write_midi(filename)

Generate a MIDI file for the set of notes.

We can now create some music:

    from note import *
    import random

    ns = NoteSet()
    for i in range(200):
        pitch = random.randrange(40, 80)
        time = random.uniform(0, 10)
        dur = random.uniform(.1, 1)
        vol = random.uniform(.1, .8)
        ns.add(Note(time, dur, pitch, vol))
    ns.done()
    ns.write_midi("/random.midi")

This plays 200 notes randomly spaced over 40 seconds
(10 4-beat measures at quarter=60),
with random duration, pitch, and volume.

[Listen](https://github.com/davidpanderson/music/blob/main/random.mp3?raw=true)

Other members of NoteSet:

    noteset.add_pedal(pedal)

Add a pedal application.

    noteset.set_tempo(144)

Set the tempo of the entire piece to 144 beats per minute.
Do this before calling done().
This specifies a single tempo for the entire piece.
If you want to vary the tempo within the piece, don't use this;
use the [nuance functions](https://github.com/davidpanderson/music/wiki/Nuance.py) instead.

    noteset.add_list(time, list)

inserts a list of Notes at the given time;
i.e., that offset is added to the start time of each note.

    noteset.add_measure(t)

Add a measure boundary at time t.

    noteset.add_measures(t, dt, n)

Add n measure boundaries, starting at t and separated by dt.

    noteset.print()

prints the notes and measure boundaries in human-readable form.

    noteset.remove_overlap()

removes notes that start while a note of the same pitch is active;
some synthesizers don't handle this well.
This can be used to clean up algorithmic compositions.
