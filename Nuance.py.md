This module contains functions that let you add nuance
(variation in volume, timing, and articulation)
to a piece of music represented as a [NoteSet](https://github.com/davidpanderson/music/wiki/Note.py).

# Note selection

Some of the nuance functions let you select a set of notes using a "selector" function:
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

selects eighth notes that are topmost
(i.e. the highest sounding note at their start time).
Given a NoteSet ns,
you could change the performed duration of these notes to .3 seconds by calling

    ns.perf_dur_abs(.3, top_eighths)

For brevity, you could define the selector as a lambda function:

    ns.perf_dur_abs(.3, lambda n: n.dur == 1/8 and 'top' in n.tags)

# Piecewise functions of time

Fluctuations in volume and tempo can be expressed as
"piecewise functions of time" (PFTs).
These consist of a list of "primitives",
each of which defines the function over a time interval.
For example,

    [
        linear(1, 2, 4/4),
        linear(2, 0, 4/4)
    ]

defines a function that increases linearly from 1 to 2 over a 4/4 measure,
then decreases to 0 over a measure.

Currently the only primitive is linear.
In the future we may add other primitives,
such as exponential, polynomial, and so on.

When a PFT is used for tempo control, its value is integrated,
so the value at segment boundaries doesn't matter.
When a PFT is used for other purposes, these values do matter.
Segments can be "closed" or "open" at their endpoints.
By default a segment is closed at both ends;
you can specify this with optinal "closed_start" and "closed_end" arguments.
For example,

    [
        linear(1, 2, 4/4, closed_end=False)
        linear(3, 4, 4/4)
    ]

specifies a function whose value at time 4/4 (the start of the 2nd measure) is 3.

Numula will complain is a PFT used for volume control
has missing or inconsistent values at segment boundaries
(it's OK if adjacent segments are both closed at their boundary
as long as they have the same value there).

# Volume

Volume levels are represented by floating point 0..1 (soft to loud).
This is mapped linearly to MIDI 2..127
(on Pianoteq, 1 doesn't sound for some reason).
Initially, the volume of all notes it 0.5.

Adjustments to volume levels are represented by multiplicative factors;
.5 reduces the volume by half.
You can use factors >1 if you want.
This can result in levels > 1; these are capped at 127 on conversion to MIDI.

## Adjusting volume level over time

You can adjust the volume of some or all notes using a PFT:

    NoteSet.vol_adjust_pft(pft, t0=0, pred=None)

This adjusts the volume of the selected notes
starting at t0;
i.e. the adjustment to note N is the value of PFT at (N.time - t0).

For example:

    ns.vol_adjust_pft(
        [
            linear(pp, ff, 4/4),
            linear(f, p, 4/4, closed_start=False)
        ], pred=lambda n: 'rh' in n.tags
    )

adjusts the volume of right-hand notes based on PFT
that goes from pp to ff over one measure,
then f to p over another measure.

These constants are defined; you can change them if you like.

    ppp = .15
    pp = .4
    p = .65
    mp = .9
    mf = 1.05
    f = 1.3
    ff = 1.55
    fff = 1.8

## Adjusting dynamic levels

To adjust the volume of a set of notes:

    ns.vol_adjust(factor, selector)

where "factor" is a multiplicative adjustment factor
and "selector" is a note selector function.

For example, the following "voices" to the top and bottom:
it attenuates middle notes by .7 and bottom notes by .9.

    ns.vol_adjust(.7, lambda(n): 'top' not in n.tags and 'bottom' not in n.tags)
    ns.vol_adjust(.9, lambda(n): 'bottom' in n.tags)

In some cases you might want the attenuation to depend on the note.

    ns.vol_adjust_func(func, selector)

In this case **func** is a function (possibly a lambda function) that
takes a Note argument and returns an attenuation factor.

### Example: random adjustment

The following adds a small random attenuation to all notes:

    ns.vol_adjust_func(lambda n: 1-.1*random.random(), lambda n: True)

The random number generator is called separately for each note.

### Example: metric emphasis

The following emphasizes the strong beats of 4/4 measures:

    ns.vol_adjust(.9, lambda n: n.measure_offset == 2)
    ns.vol_adjust(.8, lambda n: n.measure_offset in [1,3])
    ns.vol_adjust(.7, lambda n: n.measure_offset not in [0,1,2,3])

# Timing

"Score time" is the coordinate system in which note durations are originally specified.
The unit is a 4/4 measure; e.g., 1/4 is a quarter note.

"Performance time" is the system in which notes are actually performed.
The unit is seconds; i.e. real time.

For example, when you roll a chord,
the duration of the roll could be one beat (a score time adjustment)
or one second (a performance time adjustment).

Each note has a start time and duration (sounding time) in each system:

    n.start            # score time
    n.dur
    n.perf_start       # performance time
    n.perf_dur

The computation of note timing involves these steps:

 * Make adjustments in score time
 * Call NoteSet.done()
 * Call a "tempo function" that maps score time to performance time
 * Make adjustments in performance time.

## Articulation

If you use [Notate.py](notate.py) to specify a score,
each note's duration is the time until the next note.
In other words, the default is perfect legato.
You can add articulation - staccato, portamento, etc. -
by adjusting note durations, in either score or performance time.

## Defining the tempo function

The "tempo function" defines the tempo (in beats per minute) as a function of score time.
You specify the function by calling a sequence of primitives.
Example:

    tempo_seg(ns, 8/4, linear, [60, 80])
    tempo_seg(ns, 12/4, linear, [80, 60])

This defines a tempo that starts at 60 BPM,
increases linearly to 80 BPM over 8 beats,
then returns linearly to 60 BPM over 12 beats.

Each call to **tempo_seg()** defines the tempo over a time interval.
The next call covers the next time interval.
You must make sufficient calls to cover the score time of the piece.

Currently the only primitive is linear tempo change,
but the framework makes it easy to define other tempo primitives,
e.g. logarithmic or quadratic change.
See nuance.py for details.

## Adjusting performance time

Numula offers a number of timing adjustment function.
These modify the start times and/or durations of groups of notes.

    pause_before(ns, t, dt)

Add a pause of dt seconds before score time t.
Earlier notes that end at or after t are elongated.

    pause_after(ns, t, dt)

Add a pause of dt seconds after score time t.
Notes that start at t are elongated.

    roll(ns, t, offsets, is_up=True, is_delay=False)

"offsets" is a list of time offsets (typically negative).
These offsets are added to the performance start times of notes that start at score time t.
If "is_up" is true, they are applied from bottom pitch upwards;
otherwise from top pitch downward.
If "is_delay" is True, the range of the offsets is added to
subsequent notes, so that the roll adds a delay.

You can use the NumPy linspace() function to generate evenly-spaced lists, e.g.

    import numpy as np
    roll(ns, t, np.linspace(-.5, .1, 6))

does a roll with 6 offsets ranging from -.5 to .1.

    t_adjust_list(ns, offsets, selector)

"offsets" is a list of time offsets (seconds).
They are added to the start times of notes satisfying the selector, in time order.

    t_adjust_notes(ns, offset, selector)

The given time offset (seconds) is added to the start times of all notes
satisfying the selector.

    t_adjust_func(ns, func, selector):

For each note satisfying the selector,
the given function is called with that note,
and the result is added to the note's start time.

The following functions let you change note durations, e.g. articulation:

    perf_dur_abs(ns, dur, selector)
    pref_dur_rel(ns, factor, selector)

**perf_dur_abs()** sets the duration of the selected notes to the given value;
**pref_dur_rel()** multiplies the duration by the given factor.

    perf_dur_func(ns, func, selector)

This calls the given function to compute
the duration based on note attributes.


## Adjusting score time

You can adjust note durations in score time using:

    score_dur_abs(ns, dur, selector)
    score_dur_rel(ns, factor, selector)

**score_dur_abs()** sets the duration of the selected notes to the given value;
**score_dur_rel()** multiplies the duration by the given factor.

    score_dur_func(ns, func, selector)

This calls the given function to compute
the duration based on note attributes.
For example:

    score_dur_func(ns, lambda n: n.dur-1/16, lambda n: n.dur>1/8)

shortens all notes longer than an eighth by a sixteenth;
i.e. it leaves a small gap until the next note.
