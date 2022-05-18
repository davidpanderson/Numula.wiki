To read a MIDI file into a NoteSet:

    import read_midifile
    ns = read_midifile.read_midifile(filename, use_velocity=True)

This reads the MIDI file and converts pairs of note_on and note_off MIDI events into Notes.

The file may consist of multiple tracks;
notes from track N are tagged with "trackN".

I **use_velocity** is False, notes are created with vol=.5;
otherwise the volume is velocity/128.