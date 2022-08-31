# Numula: a Python library for nuanced computer music

Numula* is a set of Python tools for making computer-rendered music with
[nuance](http://continuum-hypothesis.com/nuance.php):
variations in dynamics, timing, and articulation that are typical of human performance.
Numula can be used for algorithmic composition or to render existing compositions
(what I call [prepared performance](http://continuum-hypothesis.com/prep_perf.php)).
Numula is based on a formalism called
[MNS](http://continuum-hypothesis.com/nuance_mns.php).

Here's [an example](wiki/Example:-wasserklavier) of a piano piece ("wasserklavier" by Luciano Berio)
rendered with Numula, using [Pianoteq](https://www.modartt.com/) to generate the audio.

Numula lets you:

* Define fluctuations in tempo and dynamics
* Apply these fluctuations to all notes or any subset of notes (e.g. right-hand rubato)
* Insert pauses
* Shift notes forward or backwards in time
* Emphasize or de-emphasize notes as a function
of their position in a chord or their offset within a measure
* Change the articulation of notes
* Add random "jitter" to the timing or volume of notes.

... and so on. Each adjustment can affect all notes
or subsets of notes selected on the basis of time, pitch,
or "tags" that you can associate with notes - e.g. to mark a particular fugue voice.

These adjustments are specified:

* in Python code: the power of a programming language (functions, iteration, etc.) is available;
* separately from the score (analogous to CSS and HTML)

The output of a Numula program is a MIDI file that you can play
with a software synthesizer such as Pianoteq.

Numula also lets you position and move voices independently in the stereo soundfield.
In this case the output is a WAV file.

Numula consists of several modules:

* [nscore.py](nscore.py): classes representing notes (```Note```) and scores (```Score```).
* [notate.py](notate.py): create a ```Score``` using a compact textual notation.
* [nuance.py](nuance.py): apply nuance to a ```Score```.
* [nuance_notate.py](nuance_notate.py): define nuance using a compact textual notation.
* [pianoteq.py](pianoteq.py): use the [Pianoteq](https://www.modartt.com/) software synthesizer to play a ```Score``` or render it as a WAV file.
* [read_midifile.py](read_midifile.py): create a ```Score``` from a MIDI file.
* [spatialize.py](spatialize.py): apply stereo spatialization to WAV files.

Numula is oriented towards keyboard music:
it controls the timing and volume of notes,
but not (for example) the attack type or variation within a note.
It doesn't currently handle multiple instruments or MIDI channels.

Numula could be implemented on top of [Music21](https://web.mit.edu/music21/),
and this might be worth doing at some point,
since Music21 provides many ways of importing scores.
However, Music21 is gigantic, and for our purposes only a small part of it is needed.
Numula implements this part in a clean and simple way.

Numula uses the [MIDIUtil](https://github.com/MarkCWirt/MIDIUtil) module to write MIDI files.
For simplicity this file is included with Numula.

## Bugs and feature requests

If you find a bug in Numula please create an issue in this repo.

I've found that each time I make a new piece with Numula,
I need new features.
You'll probably find this too.
If so, please create an issue explaining what you need.

---
\* NOOM-yoo-luh.  The name refers to FORMULA, a Forth-based music language
from which Numula borrows some ideas.
