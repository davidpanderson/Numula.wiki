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

First, you define the overall dynamic level
by calling a sequence of primitives,
each of which defines the volume over an
interval of score time.
Currently there is only one primitive:

    vol_linear(note_set, start_vol, end_vol, dt)

This specifies a linear change from start_vol to end_vol
over a time interval dt.
For example:

    def set_vol(ns):
        vol(ns, ppp, mp, 18/8)
        vol(ns, mp, pp, 12/8)

defines a volume function that goes from ppp to mp
over 9 beats, then down to pp over 6 beats.

Volume constants:

    ppp = .01
    pp = .14
    p = .28
    mp = .42
    mf = .56
    f = .70
    ff = .84
    fff = .99

## Adjusting dynamic levels

The general primitive is:

    vol_adjust(ns, factor, selector)

where "factor" is the multiplicative adjustment factor (0..1)
and "selector" is a function (typically a lambda function) saying
what notes are affected.
The following note attributes can be used:

    note.time (score time)
    note.nchord (how many notes are simultaneous with this one)
    note.tags (tags)

Besides the ones you assign yourself, two additional tags exist:
"lowest" is true if the note is the lowest one sounding at its start time,
and "highest" is true if it's the highest.

### Chord voicing

Suppose you want to voice chords so that in chords of 3 or more notes,
the middle notes are adjusted by .7 and the bottom note by .9.

    vol_adjust(ns, .7, lambda(n): n.nchord > 2 and 'highest' not in n.tags and 'lowest' not in n.tags)
    vol_adjust(ns, .9, lambda(n): n.nchord > 2 and lowest in n.tags)

### Random adjustment

    vol_adjust(ns, 1-.1*random.random(), lambda(n): True)

### Metric emphasis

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

