If you have [Pianoteq 7](https://www.modartt.com/) installed

    import pianoteq
    pianoteq.play(midi_filename)

plays the given MIDI file.

    pianoteq.midi_to_wav(ifile, ofile, mono=False)

renders the given MIDI file to a WAV file,
with 44.1K sampling rate and stereo 16-bit samples.
If ```mono``` is True, the file is still stereo,
but its L and R signals are (almost) the same.
Otherwise Pianoteq generates a stereo field with
bass to the left and treble to the right.