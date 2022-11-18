If you have [Pianoteq](https://www.modartt.com/) installed,
you can access it from Numula.

On Windows and Mac, Modula looks for the Pianoteq executable
where the installer puts it by default.
On Linux, it looks for it in the current directory.
It looks for version 8, then version 7.

## Playing a MIDI file

```python
import numula.pianoteq as pianoteq

pianoteq.play(midi_filename, preset=None)
```

plays the given MIDI file.
If ```preset``` is present, it specifies a Pianoteq [preset](https://github.com/davidpanderson/Numula/blob/main/pianoteq_presets.txt)
 (e.g., "NY Steinway Model D").

## Playing a Score

You can also play a ```Score``` directly:

```python
pianoteq.play_score(ns)
```

This writes the Score to a temp MIDI file, then plays it.

## Rendering to a .WAV file

To render a MIDI file to a .WAV file:

```python
pianoteq.midi_to_wav(ifile, ofile, mono=False, preset=None)
```

The WAV file will have
a 44.1K sampling rate and stereo 16-bit samples.
If ```mono``` is True, the file is stereo,
but its L and R signals are (almost) the same.
Otherwise Pianoteq generates a stereo soundfield with
bass to the left and treble to the right.
