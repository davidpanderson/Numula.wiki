If you have [Pianoteq 7](https://www.modartt.com/) installed:

```python
import numula.pianoteq as pianoteq

pianoteq.play(midi_filename, preset=None)
```

plays the given MIDI file.
If ```preset``` is present, it specifies a Pianoteq [preset](https://github.com/davidpanderson/Numula/blob/main/pianoteq_presets.txt)
 (e.g., "NY Steinway Model D").

You can also play a ```Score``` directly:

```python
pianoteq.play_score(ns)
```

This writes the Score to a temp MIDI file, then plays it.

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

## Pianoteq executable location

On Windows and Mac, these functions look for the Pianoteq executable
where the installer puts it by default.
On Linux, it looks for it in the current directory.