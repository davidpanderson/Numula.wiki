# Numula: a Python library for nuanced computer music

Numula (NOOMyooluh) is a set of Python tools for generating music with "nuance":
variations in dynamics, timing, and articulation
that are typical of human performance.
It can be used for algorithmic composition or to render human compositions.
The output of an Numula program is a MIDI file that you can play
with a software synthesizer, e.g. [Pianoteq](https://www.modartt.com/).

Numula consists of three modules:

* [note.py](note.py): classes representing notes and sets of notes.
* [notate.py](notate.py): a textual notation for entering scores.
* [nuance.py](Nuance.py): functions that apply nuance to a piece.

Numula requires MIDIUtils, which you can install with

    pip install midiutils

Numula is oriented towards keyboard music.
It controls the timing and volume of notes,
but not (for example) the attack type or variation within a note.
It doesn't currently handle multiple instruments or MIDI channels.

Numula borrows some ideas from FORMULA, a Forth-based music language.

Numula could be implemented on top of [Music21](https://web.mit.edu/music21/),
and this might be worth doing at some point.
But Music21 is gigantic, and for our purposes only a small part of it is needed.
Numula implements this part in a clean and simple way.

Numula should work with Python 2 or 3.

If you find a bug in Numula, or want a feature, please create an issue in this repo.