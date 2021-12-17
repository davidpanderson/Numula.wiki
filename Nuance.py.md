This module contains functions that let you add nuance
(variation in volume, timing, and articulation)
to a piece of music represented as a [NoteSet](wiki/note.py).

# Note selection

Some of the nuance functions let you select a set of notes using "predicate" function:
a boolean-valued function taking a Note argument.
These functions can refer to any of the Note attributes, including:

 * note.time, note.dur: the note's start time and duration in score units.
 * note.pitch: the note's pitch
 * note.tags: the list of tags associated with the note.
   Two tags are computed for you:
   "top" means the note has the highest pitch of the notes
   sounding at its start time,
   and "bottom" means it has the lowest pitch.
 * note.measure_offset: the offset (in score units) from the last measure boundary to the note's start time.

For example:

    def top_eighths(note):
        return note.dur == 1/8 and 'top' in note.tags

selects eighth notes that are the highest when they start.
You could change the performed duration of these notes to .3 seconds by calling

    dur_abs(ns, .3, top_eighths)

You could define the selector as a lambda function:

    dur_abs(ns, .3 lambda n: n.dur == 1/8 and 'top' in n.tags)

# Volume

Volume levels are represented by floating point 0..1 (soft to loud).
This is mapped linearly to MIDI 2..127
(on Pianoteq, 1 doesn't sound for some reason).

Adjustments to volume levels are represented by multiplicative factors;
.5 reduces the volume by half.
You can use adjustments >1 if you want;
this can result in levels > 1; these are capped at 127 on conversion to MIDI.

Setting volumes is a two step process.
First you specify an "overall volume level", which may change over time.
Then you make adjustments to individual notes or groups of notes.

## Overall volume level

You specify the overall volume level
by calling a sequence of primitives,
each of which specifies the volume over an
interval of score time.
Currently there is only one primitive:

    vol_linear(note_set, start_vol, end_vol, dt)

This specifies a linear change from start_vol to end_vol
over a time interval dt.
For example:

    def set_vol(ns):
        vol(ns, ppp, mp, 18/8)
        vol(ns, mp, pp, 12/8)

specifies a volume level that goes from ppp to mp
over 9 beats, then down to pp over 6 beats.

You can use these constants:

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

where "factor" is a multiplicative adjustment factor (0..1)
and "selector" is a function (typically a lambda function) indicating
what notes are affected.
The following note attributes can be used in the selector:

    note.time (score time)
    note.nchord (how many notes are simultaneous with this one)
    note.tags (tags)

Besides the ones you assign yourself, two additional tags are predefined:
"lowest" is present if the note is the lowest one sounding at its start time,
and "highest" is present if it's the highest.

### Voicing to the top and bottom

The following attenuates middle notes by .7 and bottom notes by .9.

    vol_adjust(ns, .7, lambda(n): 'highest' not in n.tags and 'lowest' not in n.tags)
    vol_adjust(ns, .9, lambda(n): 'lowest' in n.tags)

### Random adjustment

The following adds a small random attenuation to all notes:

    vol_adjust(ns, 1-.1*random.random(), lambda(n): True)

### Metric emphasis

# Timing

"Score time" is the coordinate system in which note durations are originally specified.
The unit is a 4/4 measure; e.g., 1/4 is a quarter note.

"Performance time" is the system in which notes are actually performed.
The unit is seconds; ie. it's real time.

Assigning note timing is a two step process.
First you convert score time to performance time,
then you make adjustments in performance time.

## Setting performance time

## Adjusting performance time

# Articulation

By default, a note's duration (its sounding time) is the same
as the time until the "next" note.
You can change this using these functions:

    score_dur_abs(ns, dur, pred)
    score_dur_rel(ns, factor, pred)

These affect the duration in score units;
they must be done before the tempo-setting process.
**score_dur_abs()** sets the duration of the selected notes to the given value;
**score_dur_rel()** multiplies the duration by the given factor.

    perf_dur_abs(ns, dur, pred)
    pref_dur_rel(ns, factor, pred)

These are similar except that they affect the "performed duration",
and must be done after the tempo-setting process.