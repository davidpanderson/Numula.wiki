# Musical Nuance Language (MNL)

MNL is a set of Python tools for generating music with "nuance":
complex variations in dynamics, timing, and articulation.
It can be used for algorithmic composition or to render human compositions.
The output of an MNL program is a MIDI file that you can play
with a software synthesizer like [Pianoteq](https://www.modartt.com/).

MNL consists of three modules:

* [note.py](note.py): classes representing notes and sets of notes.
* [notate.py](notate.py): a textual notation for entering scores.
* [nuance.py](Nuance.py): functions that apply nuance to a piece.

MNL requires MIDIUtils, which you can install with

    pip install midiutils

MNL is oriented towards keyboard music.
It controls the timing and volume of notes,
but not (for example) the attack type or variation within a note.
It doesn't currently handle multiple instruments or MIDI channels.

MNL could be implemented on top of [Music21](https://web.mit.edu/music21/),
and this might be worth doing at some point.
But Music21 is gigantic, and for our purposes only a small part of it is needed.
MNL implements this part in a clean and simple way.

MNL should work with Python 2 or 3.

If you find a bug in MNL, or want a feature, please create an issue in this repo.