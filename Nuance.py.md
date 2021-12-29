This module contains functions that let you add nuance
(variation in volume, timing, and articulation)
to a piece of music represented as a [NoteSet](https://github.com/davidpanderson/music/wiki/Note.py).

# Note selection

Some of the nuance functions let you select a set of notes using a "predicate" function:
a boolean-valued function taking a Note argument.
These functions can refer to any of the Note attributes, including:

 * n.time, n.dur: the note's start time and duration in score units.
 * n.pitch: the note's pitch
 * n.tags: the list of tags associated with the note.
   Two tags are automatically assigned:
   "top" means the note has the highest pitch of the notes
   sounding at its start time,
   and "bottom" means it has the lowest pitch.
 * n.measure_offset: the time (in score units) from the last measure boundary to the note's start time.
 * n.nchord: the number of notes with the same start time as this one.
 * n.chord_pos: of these notes, this one's pitch order (0 = lowest).

For example, the function

    def top_eighths(note):
        return note.dur == 1/8 and 'top' in note.tags

selects eighth notes that are top.
You could change the performed duration of these notes to .3 seconds by calling

    dur_abs(ns, .3, top_eighths)

For brevity, you could define the selector as a lambda function:

    dur_abs(ns, .3, lambda n: n.dur == 1/8 and 'top' in n.tags)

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
        vol_linear(ns, ppp, mp, 18/8)
        vol_linear(ns, mp, pp, 12/8)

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

To scale the volume of a set of notes:

    vol_adjust(ns, factor, pred)

where "factor" is a multiplicative adjustment factor (0..1)
and "pred" is a note selector function.

For example, the following "voices" to the top and bottom:
it attenuates middle notes by .7 and bottom notes by .9.

    vol_adjust(ns, .7, lambda(n): 'top' not in n.tags and 'bottom' not in n.tags)
    vol_adjust(ns, .9, lambda(n): 'bottom' in n.tags)

In some cases you might want the attenuation to depend on the note.

    vol_adjust_func(ns, func, pred)

In this case **func** is a function (possibly a lambda function) that
takes a Note argument and returns an attenuation factor.

### Random adjustment

The following adds a small random attenuation to all notes:

    vol_adjust_func(ns, lambda n: 1-.1*random.random(), lambda n: True)

### Metric emphasis

The following emphasizes the strong beats of 4/4 measures:

    vol_adjust(ns, .9, lambda n: n.measure_offset == 2)
    vol_adjust(ns, .8, lambda n: n.measure_offset in [1,3])
    vol_adjust(ns, .7, lambda n: n.measure_offset not in [0,1,2,3])

# Timing

"Score time" is the coordinate system in which note durations are originally specified.
The unit is a 4/4 measure; e.g., 1/4 is a quarter note.

"Performance time" is the system in which notes are actually performed.
The unit is seconds; ie. it's real time.

Assigning note timing is a three step process.

 * Add articulation in score time.
 * Specify a "tempo function" that converts score time to performance time,
 * Adjust start times in performance time.
 * Add articulation in performance time

## Defining the tempo function

The "tempo function" defines the tempo (in beats per minute) as a function of score time.
Example:

    tempo_seg(ns, 8/4, linear, [60, 80])
    tempo_seg(ns, 12/4, linear, [80, 60])

This defines a tempo that starts at 60 BPM,
increases linearly to 80 BPM over 8 beats,
then returns linearly to 60 BPM over 12 beats.

Each call to **tempo_seg()** defines the tempo over a time interval.
The next call covers the next time interval.
You must make sufficient calls to cover the score time of the piece.

Currently only linear tempo change is supported,
but the framework makes it easy to define other tempo primitives,
e.g. logarithmic or quadratic change.
See nuance.py for details.

## Adjusting performance time

    pause(ns, t, dt, before)

Adds a pause of dt seconds at score time t.
If "before" is True, the pause happens before the notes that start at t;
in that case, earlier notes that end at or after t are elongated.
If "before" is False, the pause happens after the notes that start at t,
and those notes are elongated.

    roll(ns, t, offsets, is_up=True, is_delay=False)

"offsets" is a list of time offsets (typically negative).
These offsets are added to the notes that start at t.
If "is_up" is true, they are applied from bottom pitch upwards;
otherwise from top pitch downward.
If "is_delay" is True, the range of the offsets is added to
subsequent notes, so that the roll adds a delay.

You can use the NumPy linspace() function to generate evenly-spaced lists, e.g.

    import numpy as np
    roll(ns, t, np.linspace(-.5, .1, 6))

will do a roll with 6 offsets ranging from -.5 to .1.
    

    t_adjust_list(ns, offsets, pred)

"offsets" is a list of time offsets (seconds).
They are added to the start times of notes satisfying the predicate, in time order.

    t_adjust_notes(ns, offset, pred)

The given time offset (seconds) is added to the start times of all notes
satisfying the predicate.

    t_adjust_func(ns, func, pred):

For each note satisfying the predicate,
the given function is called with that note,
and the result is added to the note's start time.
    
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


    score_dur_func(ns, func, pred)

This calls the given function to compute
the duration based on note attributes.
For example:

    score_dur_func(ns, lambda n: n.dur-1/16, lambda n: n.dir>1/8)

shortens all notes longer than an eighth by a sixteenth;
i.e. it leaves a small gap until the next note.

    perf_dur_abs(ns, dur, pred)
    pref_dur_rel(ns, factor, pred)
    pref_dur_func(ns, func, pred)

These are similar except that they affect the "performed duration",
and must be done after the tempo-setting process.