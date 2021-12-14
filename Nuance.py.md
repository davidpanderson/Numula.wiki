This module contains functions for applying nuance to a NoteSet.

# Dynamics

Dynamic levels are represented by floating point 0..1 (soft to loud).
This is mapped linearly to MIDI 2..127
(on Pianoteq, 1 doesn't sound for some reason).

Adjustments to dynamic levels are represented by multiplicative factors;
.5 reduces the volume by half.
You can use adjustments >1 if you want;
this can result in levels > 1; these are capped at 127 on conversion to MIDI.

Setting dynamics is a two step process.
First you assign a dynamic level to all notes,
then you make adjustments to them.

## Setting dynamic levels

## Adjusting dynamic levels

Chord voicing

Metric emphasis

# Timing

"Score time" is the system in which note durations are originally specified.
The unit is 4/4 measures.

"Performance time" is the system in which notes are actually performed.
It's real time, i.e. the unit is seconds.

Assigning note timing is a two step process.
First you convert score time to performance time,
then you make adjustments in performance time.

## Setting performance time

## Adjusting performance time

# Articulation

By default, a note's duration (its sounding time) is the same
as the time until the "next" note.
You can changes this using these functions:

