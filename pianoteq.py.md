If you have [Pianoteq 7](https://www.modartt.com/) installed

```python
import pianoteq
pianoteq.play(midi_filename, preset=None)
```

plays the given MIDI file.
If ```preset``` is present, it species a Pianoteq [preset](https://github.com/davidpanderson/Numula/blob/main/pianoteq_presets.txt)
 (e.g., "NY Steinway Model D").

```python
pianoteq.midi_to_wav(ifile, ofile, mono=False, preset=None)
```

renders the given MIDI file to a WAV file,
with 44.1K sampling rate and stereo 16-bit samples.
If ```mono``` is True, the file is stereo,
but its L and R signals are (almost) the same.
Otherwise Pianoteq generates a stereo soundfield with
bass to the left and treble to the right.