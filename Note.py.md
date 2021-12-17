This module defines the Note and NoteSet classes, which let you
create notes and write them to MIDI files.
They wrap the MIDIUtil module and add a bit more functionality.

# class Note

Represents a note.

    n = Note(time, dur, pitch, vol, tags=null)

creates a Note object.

 * **time**: The note's start time in "score units"
in which 1 is the duration of a 4/4 measure;
i.e. a quarter note is 0.25.
The default tempo is 60 quarters per second.
 * **dur**: The note's duration in score units.
 * **pitch**: The note's pitch in the MIDI scale (0..127, 60 = middle C).
 * **vol**: The note's volume, 0..1
 * **tags**: An optional list of text "tags";
these can be used used by [nuance functions](wiki/nuance.py) to select groups of notes.

# class NoteSet

Represents a set of notes and optionally measure boundaries.

    noteset.add(Note)

adds the given note to the set.

    noteset.add_measure(t)

Add a measure boundary at the given time.

    noteset.done()

Call this when you're done adding notes and measures.

    noteset.write_midi(filename)

generates a MIDI file for the set of notes.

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

This plays 200 random notes randomly spaced over 40 seconds
(10 4-beat measures at quarter=60),
with random duration, pitch, and volume.

[Listen](https://github.com/davidpanderson/music/blob/main/random.mp3?raw=true)

Other members of NoteSet:

    noteset.tempo = 144

sets the tempo to 144 beats per minute.

    noteset.add_list(time, list)

inserts a list of Notes at the given time;
i.e., that offset is added to the start time of each note.

    noteset.add_measure(t)

Add a measure boundary at time t.

    noteset.add_measures(t, dt, n)

Add n measure boundaries, starting at t and separated by dt.

    noteset.sort_time()

sorts the note list by start time.

    noteset.print()

prints the note list in human-readable form.

    noteset.remove_overlap()

removes notes that start while a note of the same pitch is active;
some synthesizers don't handle this well.
This can be used to clean up algorithmic compositions.
