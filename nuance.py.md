This module contains functions that let you add nuance
(variation in volume, timing, and articulation)
to a piece of music represented as a [Score](https://github.com/davidpanderson/music/wiki/nscore.py).

# Note selection

Some of the nuance functions let you select a set of notes using a "selector" function:
a boolean-valued function taking a ```Note``` argument.
These functions can refer to any of the ```Note``` attributes, including:

 * ```n.time```, ```n.dur```: the note's start time and duration in score units.
 * ```n.pitch```: the note's pitch
 * ```n.tags```: the list of tags associated with the note.
   Two tags are automatically assigned:
   "top" means the note has the highest pitch of the notes
   sounding at its start time,
   and "bottom" means it has the lowest pitch.
 * ```n.measure_offset```: the time (in score units) from the last measure boundary to the note's start time.
 * ```n.nchord```: the number of notes with the same start time as this one.
 * ```n.chord_pos```: of these notes, this one's pitch order (0 = lowest).

For example, the function

```python
def top_eighths(note):
    return note.dur == 1/8 and 'top' in note.tags
```

selects eighth notes that are topmost
(i.e. the highest sounding note at their start time).
Given a ```Score``` ns,
you could change the performed duration of these notes to .3 seconds by calling

```python
ns.perf_dur_abs(.3, top_eighths)
```

For brevity, you could define the selector as a lambda function:

```python
ns.perf_dur_abs(.3, lambda n: n.dur == 1/8 and 'top' in n.tags)
```

# Piecewise functions of time

A fluctuation in volume or tempo can be expressed as
"piecewise function of time" (PFT).
A PFT consists of a list of "primitives",
each of which defines the function over a time interval.
For example,

```python
[
    linear(1, 2, 4/4),
    linear(2, 0, 4/4)
]
```

defines a function that increases linearly from 1 to 2 over a 4/4 measure,
then decreases to 0 over a measure.
It uses a PFT primitive

```python
linear(y0, y1, dt, closed_start=True, closed_end=False)
```
that defines a segment varying linearly from y0 to y1 over a time interval dt.

When a PFT is used for tempo control, its value is integrated,
so the value at segment boundaries doesn't matter.
When a PFT is used for other purposes, these values do matter.
Segments can be "closed" or "open" at their endpoints.
By default a segment is closed at the start and open at the end;
you can specify this with optional ```closed_start``` and ```closed_end``` arguments.
For example,

```python
[
    linear(1, 2, 4/4, closed_end=True)
    linear(3, 4, 4/4)
]
```

specifies a function whose value at time 4/4 (the start of the 2nd measure) is 2.

The primitive

```python
unity(dt)
```

is equivalent to

```python
linear(1, 1, dt)
```

Numula will complain if a PFT used for volume control
has missing or inconsistent values at segment boundaries
(it's OK if adjacent segments are both closed at their boundary
as long as they have the same value there).

A more general PFT primitive is

```python
exp_curve(curvature, y0, y1, dt, closed_start=True, closed_end=False)
```

This specifies an exponential function going from y0 to y1 over a time dt.
If ```curvature``` is positive, the change is mostly at the end of the interval;
if it's negative it's mostly at the beginning.
If ```curvature``` is zero, it's the same as ```linear```.

Examples:

![](https://github.com/davidpanderson/Numula/blob/main/doc/exp5.png?raw=true)

[Tempo](https://continuum-hypothesis.com/numula/exp_tempo_5.wav) &middot;
[Volume](https://continuum-hypothesis.com/numula/exp_tempo_5.wav)

***

![](https://github.com/davidpanderson/Numula/blob/main/doc/exp2.png?raw=true)

[Tempo](https://continuum-hypothesis.com/numula/exp_tempo_2.wav) &middot;
[Volume](https://continuum-hypothesis.com/numula/exp_tempo_2.wav)

***

Curvature zero (linear):

[Tempo](https://continuum-hypothesis.com/numula/exp_tempo_0.wav) &middot;
[Volume](https://continuum-hypothesis.com/numula/exp_tempo_0.wav)

***

![](https://github.com/davidpanderson/Numula/blob/main/doc/exp-2.png?raw=true)

[Tempo](https://continuum-hypothesis.com/numula/exp_tempo_-2.wav) &middot;
[Volume](https://continuum-hypothesis.com/numula/exp_tempo_-2.wav)

***

![](https://github.com/davidpanderson/Numula/blob/main/doc/exp-5.png?raw=true)

[Tempo](https://continuum-hypothesis.com/numula/exp_tempo_-5.wav) &middot;
[Volume](https://continuum-hypothesis.com/numula/exp_tempo_-5.wav)

***

For tempo control, an additional primitive is available:

```python
delta(dt, after=False)
```

This inserts a pause of ```dt``` seconds at the current PFT time.
If ```after``` is True, the pause occurs after notes that begin at this time.

The analogous primitive for volume control is

```python
spike(value)
```

This specifies the value of the PFT at the current time.
It overrides the "closed" attributes of the previous and following primitive.

# Volume

Volume levels are represented by floating point 0..1 (soft to loud).
This is mapped linearly to MIDI 2..127
(on Pianoteq, 1 doesn't sound for some reason).
Initially, the volume of all notes is 0.5.

Adjustments to volume levels are represented by multiplicative factors;
.5 reduces the volume by half.
You can use factors >1 if you want.
This can result in levels > 1; these are capped at 127 on conversion to MIDI.

These constants are defined; you can change them if you like.

```python
ppp = .15
pp = .4
p = .65
mp = .9
mf = 1.05
f = 1.3
ff = 1.55
fff = 1.8
```
## Varying volume over time

You can scale the volume of some or all notes using a PFT:

```python
ns.vol_adjust_pft(pft, t0=0, pred=None)
```

This scales the volume of the selected notes starting at t0;
i.e. the scale factor for note N is the value of PFT at (N.time - t0).

For example:

```python
ns.vol_adjust_pft(
    [
        linear(pp, ff, 4/4),
        linear(f, p, 4/4, closed_start=False)
    ], pred=lambda n: 'rh' in n.tags
)
```

scales the volume of right-hand notes based on a PFT
that goes from pp to ff over one measure,
then f to p over another measure.

## Adjusting volume

To adjust the volume of a set of notes:

```python
ns.vol_adjust(factor, selector)
```

where ```factor``` is a multiplicative adjustment factor
(usually close to 1)
and ```selector"``` is a note selector function.

For example, the following "voices" to the top and bottom:
it scales middle notes by .7 and bottom notes by .9.

```python
ns.vol_adjust(.7, lambda(n): 'top' not in n.tags and 'bottom' not in n.tags)
ns.vol_adjust(.9, lambda(n): 'bottom' in n.tags)
```

In some cases you might want the scale factor to depend on the note.

```python
ns.vol_adjust_func(func, selector)
```

In this case ```func``` is a function (possibly a lambda function) that
takes a ```Note``` argument and returns a scale factor.

### Example: metric emphasis

The following emphasizes the strong beats of 4/4 measures:

```python
ns.vol_adjust(.9, lambda n: n.measure_offset == 2)
ns.vol_adjust(.8, lambda n: n.measure_offset in [1,3])
ns.vol_adjust(.7, lambda n: n.measure_offset not in [0,1,2,3])
```

## Random volume perturbation

```python
ns.v_random_uniform(min, max, pred=None):
ns.v_random_normal(stddev, max_sigma, pred=None):
```
These functions scale the volumes of selected notes by a random amount.
For ```v_random_uniform()```, the scale factor is chosen from a uniform distribution between ```min``` and ```max```.
For ```v_random_normal()```, the scale factor is chosen from a normal distribution with mean one
and the given standard deviation.  Factors with sigma > max_sigma are not used.

# Timing

"Score time" is the coordinate system in which note durations are originally specified.
The unit is a 4/4 measure; e.g., 1/4 is a quarter note.

"Performance time" is the system in which notes are performed.
The unit is seconds; i.e. real time.

Each note has a start time and duration (sounding time) in each system:

```python
n.time             # score time
n.dur
n.perf_time        # performance time
n.perf_dur
```

The computation of note timing involves these steps:

 * Make adjustments in score time
 * Call ```ns.done()``` (ns is the Score object)
 * Make adjustments in performance time.

## Adjusting tempo

To adjust the tempo of a set of notes:

```python
ns.tempo_adjust_pft(pft, t0, pred=None, normalize=False, bpm=True)
```

This applies the tempo adjustment defined by the given PFT,
starting at score time t0,
to the selected notes.
If no selector is given, the adjustment is also applied to pedal events during
the domain of the PFT.

The value of the PFT is in units of beats per minute.

This is typically used to set the overall (time-varying) tempo of a piece.
Additional fluctuations can be layered on top of this.
If "normalize" is True, the adjustment is scaled so that the adjusted notes
synch up with other notes at the end of the period.
This can be used, for example, to apply rubato to right hand notes
without modifying the left hand.

The same units (beats per minute) are used in specifying these
additional fluctuations, but their meaning is different:
120 means speed up by a factor of two, 30 means slow down by a factor of two.

Example:

```python
ns.tempo_adjust_pft(
    [
        linear(60, 120, 4/4),
        delta(.1),
        linear(120, 60, 4/4)
    ], normalize=True,
    pred=lambda n: 'rh' in n.tags
)
```

causes the right hand notes (tagged with 'rh') to speed up and slow down over 2 measures,
with a slight pause in the middle,
synching up with other notes at the end.

As an example, consider the following from Chopin's 1st Nocturne:

![](https://github.com/davidpanderson/Numula/blob/main/doc/chopin.png?raw=true)

We can use Numula to play the 11 against 6 precisely, but that sounds robotic.
Instead, we use ```tempo_adjust_pft()``` with normalize=True to speed up and then slow down the RH notes,
while not changine the LH.
The source code is [here](https://github.com/davidpanderson/Numula/blob/main/nocturne.py);
the audio result is [here](https://continuum-hypothesis.com/numula/nocturne.mp3).

## Adjusting performance time

Numula offers a number of timing adjustment function.
These modify the start times and/or durations of groups of notes.

```python
ns.pause_before(t, dt)
```

Add a pause of ```dt``` seconds before score time ```t```.
Earlier notes that end at or after ```t``` are elongated.

```python
ns.pause_after(t, dt)
```

Add a pause of ```dt``` seconds after score time ```t```.
Notes that start at t are elongated.

```python
ns.roll(t, offsets, is_up=True, is_delay=False)
```

```offsets``` is a list of time offsets (typically negative).
These offsets are added to the performance start times of notes that start at score time t.
If ```is_up``` is true, they are applied from bottom pitch upwards;
otherwise from top pitch downward.
If ```is_delay``` is True, the range of the offsets is added to
subsequent notes, so that the roll adds a delay.

You can use the NumPy linspace() function to generate evenly-spaced lists, e.g.

```python
import numpy as np
ns.roll(t, np.linspace(-.5, .1, 6))
```

does a roll with 6 offsets ranging from -.5 to .1.

```python
ns.t_adjust_list(offsets, selector)
```

```offsets``` is a list of time offsets (seconds).
They are added to the start times of notes satisfying the selector, in time order.

```python
ns.t_adjust_notes(offset, selector)
```

The given time offset (seconds) is added to the start times of all notes
satisfying the selector.

```python
ns.t_adjust_func(func, selector):
```

For each note satisfying the selector,
the given function is called with that note,
and the result is added to the note's start time.

## Articulation

If you use [Notate.py](notate.py) to specify a score,
each note's duration is the time until the next note.
In other words, the default is perfect legato.
You can add articulation - staccato, portamento, etc. -
by adjusting note durations, in either score or performance time.

The following functions let you change note durations:

```python
ns.perf_dur_abs(dur, selector)
ns.perf_dur_rel(factor, selector)
```

```perf_dur_abs()``` sets the duration of the selected notes to the given value;
```pref_dur_rel()``` multiplies the duration by the given factor.

```python
ns.perf_dur_func(func, selector)
```

This calls the given function to compute
the duration based on note attributes.

You can adjust the duration of a set of notes using a PFT.

```python
ns.perf_dur_pft(pft, t0, selector=None, rel=True)
```

* ```pft``` is a PFT that describes time-varying articulation according to ```rel```
* ```t0```: the score time when the adjustment begins
* ```selector```: an optional selector
* ```rel```: if True, the duration of a note at time T is multiplied
  by the value of the PFT at T.
  If False, the duration is set to the value of the PFT.

For example:

```python
ns.perf_dur_pft([
    linear(.1, 1.2, 4/4)
    ], 0, lambda n: 'rh' in n.tags
)
```

varies the articulation of right-hand notes linearly from
staccato to legato over a 4/4 measure, starting at the beginning of the score.

The above primitives adjust performance time.
You can adjust note durations in score time using:

```python
ns.score_dur_abs(dur, selector)
ns.score_dur_rel(factor, selector)
```

```score_dur_abs()``` sets the duration of the selected notes to the given value;
```score_dur_rel()``` multiplies the duration by the given factor.

```python
ns.score_dur_func(func, selector)
```

This calls the given function to compute
the duration based on note attributes.
For example:

```python
ns.score_dur_func(lambda n: n.dur-1/16, lambda n: n.dur>1/8)
```

shortens all notes longer than an eighth by a sixteenth;
i.e. it leaves a small gap until the next note.

## Random time perturbation

```python
ns.t_random_uniform(min, max, pred=None):
ns.t_random_normal(stddev, max_sigma, pred=None):
```
These functions change the start time of selected notes by a random amount; the end time is not changed.
For ```t_random_uniform()```, the offset is chosen from a uniform distribution between ```min``` and ```max```.
For ```t_random_normal()```, the offset is chosen from a normal distribution with mean zero
and the given standard deviation.  Offsets with sigma > max_sigma are not used.

## Virtual sustain pedal

```python
ns.sustain(t0, t1, pred)
```

Change the duration of selected notes starting between ```t0``` and ```t1```
so that they end at ```t1```.
This is like a sustain pedal that is selective in the sense
that it applies to some notes and not others.

## Structuring nuance specifications

If you try to make a rendition that approximates a human performance
(or has a similar level of complexity)
you'll find that it takes a lot of thought, work, and time.
Here are some general guidelines:

* Use multiple layers: for example, one PFT to vary volume
at the phrase/section level (~8 measures)
and another PFT for the beat/measure level.
Similarly for timing.
Numula's primitives are multiplicative for the most part,
so they layer easily.

* For pieces with a lot of structure,
you want to be able to use programming constructs
(loops, functions, etc.) to compactly express nuance.
One way to do this is to use Python code to build PFTs
(append segments to a list).

* Tag notes in a way that facilitates nuance specification.
For piano pieces, you'll probably want to tag the LH and RH.
You can also tag particular themes or motifs,
or any other grouping that you want to target.
The textual notation provides a ```<tag ... tag)``` feature for this purpose.

## Efficiency

The nuance functions all do a traversal of the time-ordered notes in a score.
For example, ```pause_after()``` scans the score until it reaches the time of the pause,
then adjusts the start times of all the subsequent notes.
If the score has lots of notes and you use lots of nuance functions,
it's possible that performance could become an issue
(although modern computers are so fast that this is unlikely).

PFTs are inherently efficient.
When you apply a PFT (say, with ```tempo_adjust_pft()```),
Numula scans the score until it reaches the start time of the PFT;
then it traverses the score and the PFT in parallel,
and stops when the end of one of them is reached.

Another possible way to increase efficiency (not currently implemented)
would be to let you apply nuance
to separate sections of a score, then combine them.