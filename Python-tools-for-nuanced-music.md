# Music Nuance Language (MNL)

MNL is a set of Python tools for generating music with "nuance":
complex variations in dynamics, timing, and articulation.
It can be used for algorithmic composition, or to render existing compositions.
The output of an MNL program is a MIDI file that you can play
with a software synthesizer like Pianoteq.

MNL consists of three modules:

* [note.py](wiki/note.py): basic classes representing notes and sets of notes.
* [notate.py](wiki/notate.py): a textual notation that facilitates entering existing scores.
* [nuance.py](wiki/Nuance.py): functions for applying nuance to a piece.

Note: MNL could be implemented on top of Music21,
and this might be worth doing at some point.
But Music21 is gigantic, and for our purposes only a small part of it is needed.
MNL implements this part in a clean and simple way.

