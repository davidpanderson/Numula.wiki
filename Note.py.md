This module defines the Note, Pedal, and NoteSet classes, which let you
create notes and write them to MIDI files.
It wraps the MIDIUtil module and adds a bit more functionality.

# class Note

Represents a note, with a specified start time, duration, pitch, and volume.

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

Represents an application of the sustain or sostenuto pedal.

   p = Pedal(time, dur, level=1, sostenuto=False)

Parameters:

 * **time**: when the pedal is depressed.
 * **dur**: how long the pedal remains depressed.
 * **level**: the level of sustain (0 to 1).  Specifies half-pedaling of different levels.
 * **sostenuto**: if set, simulate the sostenuto (middle) pedal.
  Notes that are sounding when the pedal is depressed
  continue to sound until the pedal is released.

# class Measure

Represents a measure (i.e. a metric unit).

    m = Measure(t, type)

 * **t**: start time of the measure
 * **type**: a string of your choosing describing the metric structure of the measure.

For example:

    Measure(0, '2+2+3/8')

could represent a measure 2+2+3 either notes, starting at time 0.

Thus, for example,

# class NoteSet

Represents a set of notes, pedal applications, and measure boundaries.

    noteset.insert_note(Note)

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

    noteset.append_note(note)

A NoteSet has a "current time", initially zero.
append_note() adds a note starting at that time.
It doesn't change the current time.

    noteset.advance_time(dt)

Adds dt to the current time.
dt may be positive or negative.

    noteset.insert_ns(t, noteset)

Merge another NoteSet into this one, starting at time t.
The notes, pedals, and measure boundaries are added to this NoteSet,
with t added to their start times.

    noteset.append_ns(notesets)

"notesets" is a list of NoteSet objects.
Insert all them into this Noteset,
starting at the current time.
The advance the current time by the duration of the longest one.

    noteset.insert_pedal(pedal)

Add a pedal application.

    noteset.set_tempo(144)

Set the tempo of the entire piece to 144 beats per minute.
Do this before calling done().
This specifies a single tempo for the entire piece.
If you want to vary the tempo within the piece, don't use this;
use the [nuance functions](https://github.com/davidpanderson/music/wiki/Nuance.py) instead.

    noteset.insert_measure(t)

Add a measure boundary at time t.

    noteset.print()

prints the notes and measure boundaries in human-readable form.