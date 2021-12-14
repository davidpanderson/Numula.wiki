# class Note

Represents a note.

    note.time

The onset time of the note in "score units"
in which 1 is the duration of a 4/4 measure;
i.e. a quarter note is 0.25.

    note.dur

The duration of the note in score units.

    note.pitch

The pitch of the node in the 0..127 MIDI scale

    note.vol

The volume of the note, 0..1

    note.tags

A list of textual "tags";
this is used by nuance primitives to select groups of notes.

    Note(time, dur, pitch, vol, tags=null)

Returns a Note object.

# class NoteSet

Represents a set of notes.

    noteset.add(Note)

Add the given note to the set.

    noteset.add_list(time, list)

Insert a list of Notes at the given time;
that offset is added to the onset time of each note.

    noteset.write_midi(tempo, filename)

Generate a MIDI file for the set of notes.
"tempo" is in beats per minute.

    noteset.sort_time()

Sort the note list by onset time.

    noteset.print()

Print the note list in human-readable form.

    noteset.remove_overlap()

Remove notes that start while a note of the same pitch is active.
Useful for cleaning up algorithmic compositions.


