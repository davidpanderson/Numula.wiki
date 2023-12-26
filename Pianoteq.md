If you have [Pianoteq](https://www.modartt.com/) installed,
you can access it from Numula.

On Windows and Mac, Numula looks for the Pianoteq executable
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
pianoteq.play_score(ns, preset=None)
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

## Controlling Pianoteq via RPC

Starting with version 7.5, Pianoteq can be controlled programmatically
using network RPCs.
Numula provides a Python API for this.
Do the following to run Pianoteq as a server:
```python
import pianoteq_rpc
pianoteq_rpc.start_server()
```
You can then do:
```
pianoteq_rpc.loadMidiFile(filename)
pianoteq_rpc.midiPlay()
pianoteq_rpc.midiSeek(seconds)
pianotrq_rpc.midiStop()
```

This has the advantage that when you're working on a piece,
you don't have to repeatedly close Pianoteq windows.