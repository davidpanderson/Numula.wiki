# Music Nuance Language (MNL)

MNL is a set of Python modules are generating music with "nuance":
complex variation in dynamics, timing, and articulation.
The output of an MNL program is a MIDI file that you can play
with a software synthesizer like Pianoteq.

MNL also includes tools for creating the musical structures to which nuance is applied.
It supports two general types of music:

* Music that's algorithmically generated.
* Existing scores.  It provides a textual notation
that facilitates entering these.

Note: I could have implemented MNL on top of Music21,
and this might be worth doing at some point.
But Music21 is gigantic; for my purposes I only needed a small part of it,
and it was easier for me to implement this myself.

# class Note

# class NoteSet

# Textual notation
