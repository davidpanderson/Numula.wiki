# class Note

Represents a note.

    n = Note(time, dur, pitch, vol, tags=null)

creates a Note object.

 * **time**: The start time of the note in "score units"
in which 1 is the duration of a 4/4 measure;
i.e. a quarter note is 0.25.
The default tempo is 60 quarters per second.
 * **dur**: The duration of the note in score units.
 * **pitch**: The pitch of the node in the 0..127 MIDI scale
 * **vol**: The volume of the note, 0..1
 * **tags**: An optional list of text "tags";
these can be used used by [nuance primitives](wiki/nuance.py) to select groups of notes.

# class NoteSet

Represents a set of notes.

    noteset.add(Note)

Add the given note to the set.

    noteset.add_list(time, list)

Insert a list of Notes at the given time;
that offset is added to the onset time of each note.

    noteset.write_midi(filename)

Generate a MIDI file for the set of notes.
"tempo" is in beats per minute.

    noteset.sort_time()

Sort the note list by onset time.

    noteset.print()

Print the note list in human-readable form.

    noteset.remove_overlap()

Remove notes that start while a note of the same pitch is active.
Useful for cleaning up algorithmic compositions.


