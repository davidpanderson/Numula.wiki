The `nscore` module lets you create data structures representing musical scores.
```python
from numula.nscore import *
```

# class `Note`

Represents a note, with a specified start time, duration, pitch, and volume.
```python
Note(
    time: float,
    dur: float,
    pitch: int,
    vol: float,
    tags: list[str] = []
)
```
Creates a `Note` object.  Parameters:

 * `time`: The note's start time in "score units"
in which 1 is the duration of a 4/4 measure;
i.e. a 'beat' is 0.25 score units.
The default tempo is 60 beats per minute.
 * `dur`: The note's duration (i.e. the amount of time it sounds) in score units.
 * `pitch`: The note's pitch in the MIDI scale (0..127, 60 = middle C).
 * `vol`: The note's volume, 0..1
 * `tags`: An optional list of text "tags";
these and other note attributes can be used used by nuance functions to
[select groups of notes](Note-selectors).

If you're entering a score,
you typically don't create `Note` objects directly.
Instead, use a [shorthand notation](Shorthand-notations) that
creates them for you.

# class `Score`

Represents a set of notes, pedal applications, and measures.
```python
Score(tempo: float = 60)
```
Creates a `Score`.
`tempo` is in beats per minute.
To vary the tempo within the piece,
use the [timing control functions](Timing-control).

```python
Score.insert_note(note: Note)
```
Add the given note to the score.

```python
Score.write_midi(filename: str)
```
Generate a MIDI file for the score.

We can now create some music:
```python
import random

ns = Score()
for i in range(200):
    time = random.uniform(0, 10)
    dur = random.uniform(.1, 1)
    pitch = random.randrange(40, 80)
    vol = random.uniform(.1, .8)
    ns.insert_note(Note(time, dur, pitch, vol))
ns.write_midi("random.midi")
```
This plays 200 notes randomly spaced over 40 seconds
(10 4-beat measures at quarter=60),
with random duration, pitch, and volume.

[Listen](https://continuum-hypothesis.com/numula/random.mp3)

Other members of `Score`:
```python
Score.append_note(note: Note)
```
A `Score` has a "current time", initially zero.
`append_note()` adds a note starting at that time.
It doesn't change the current time.

```python
Score.advance_time(dt: float)
```
Add `dt` to the current time.
`dt` may be positive or negative.
```python
Score.insert_score(
    score: Score,
    t: float = 0,
    tag: str = ''
)
```
Merge another `Score` into this one, starting at time `t`.
The other score's notes, pedals, and measure boundaries
are added to this `Score`,
with `t` added to their start times.
If `tag` is specified, tag the added notes.

```python
Score.append_score(
    score: Score,
    tag = ''
)
```

Append the given `Score` to this one.
If `tag` is specified, tag the added notes.

```python
Score.append_scores(
    scores: list[Score],
    tag = ''
)
```

Insert the given scores into this `Score`,
starting at the current time.
Then advance the current time by the duration of the longest `Score`.

```python
Score.tag(tag: str)
```

Add the given tag to all notes in the score.

```python
Score.trim(
    t0: float,
    t1: float
)
```
Trim the score to the time range [t0...t1].

```python
print(ns)
```
prints the score's notes,pedals, and measure boundaries in human-readable form.

# class `Measure`

Represents a measure (i.e. a metric unit).
```python
Measure(
    t: float,
    dur: float,
    type: str
)
```
 * `t`: start time of the measure
 * `dur`: duration of the measure
 * `type`: a string of your choosing describing the metric structure of the measure.

For example:
```python
Measure(0., '2+2+3/8')
```
could represent a measure of 2+2+3 eighth notes, starting at time 0.

```python
Score.insert_measure(m: Measure)
```
Add a `Measure` object to a `Score`.

```python
Score.append_measure(
    duration: float,
    type: str
)
```
Append a measure of the given duration and type to a `Score`.

Measures are optional.
They provide a framework for nuance based on position in the measure.
For example, if you've added Measures to a score
you can do things like:
```python
Score.vol_adjust(
    0.9,
    lambda n: n.measure_type=='4/4' and n.measure_offset in [1, 2, 3]
)
Score.vol_adjust(
    0.8,
    lambda n: n.measure_type=='4/4' and n.measure_offset not in [0, 1, 2, 3]
)
```
attenuates the volume of notes in 4/4 measures based on their position:

 * The downbeat is not attenuated
 * The 2nd, 3rd, and 4th beats are attenuated by .9
 * Other notes are attenuated by .8

# Ornaments

You can express an ornament
(trill, mordent, turn, etc.) directly, as a list of notes.
However, it's useful to have ornament constructs that
* are compact (you don't have to list all the notes in a trill)
* make it clear that it's an ornament
* do the timing calculations for you
* generate tags
so that you can add nuance (timing, volume, articulation)
to specific ornaments, or ornaments of a particular type.

## Initial ornaments

Numula supports a class of ornaments that we call 'initial ornaments'.
These consist of a sequence of 'ornament notes'
optionally followed by a 'main note', with the restrictions that:

* the ornament notes have equal score duration;
* the ornament involves 3 pitches:
the pitch of the main note, and 'upper' and 'lower' pitches,
typically a half or whole step from the main pitch.

There are two timing options:

* 'before': the ornament notes are before the nominal start time
of the main note.
* 'after': the ornament notes begin at the nominal start time
of the main note.
The main note sounds after the ornament notes;
its duration is reduced accordingly.
If the duration of the ornament exceeds the nominal
duration of the main note, the main note does not sound.

Not all ornaments are initial; for example:
* the rhythm changes, e.g. a triplet at the end of a trill;
* the ornament (e.g. a turn) is in the middle of the main note.

## Ornament patterns

An 'ornament pattern' is a sequence of main/upper/lower pitches
possibly with a repeating part.
We use a textual notation where
the lower, main, and upper notes are represented by 0, 1, and 2,
and the repeating part is enclosed in ().

Some example:
(note: the terminology for ornament patterns is inconsistent
see https://en.wikipedia.org/wiki/Ornament_(music)).

Ornaments followed by the main note:

trill
```
(21)2
(12)
```
trill with turn
```
(21)0
(12)10
```
lower mordent
```
(10)
```
upper mordent
```
(12)
```
mordent with turn
```
(21)0
```
upward mordent
```
0(12)
```
downward _mordent
```
210(12)
```

ornaments that end with the main note:
turn
```
2101
12101
```
upward mordent with turn
```
01(21)01
```
downward mordent with turn
```
2101(21)01
```
## Python API

To add an ornament to a `Score`:
```
score.append_ornament(
    pattern:str, pitches:list[int], nreps:int, before:bool,
    orn_dur:float, total_dur:float, tags:list[str]
)
```
`pattern`: the ornament pattern.

`pitches`: the pitches corresponding to 0, 1, and 2 in the pattern.

`nreps`: the number of repetitions of the pattern's repeated part.

`before`: whether the ornament is before or after the beat.

`orn_dur`: the duration of the ornament notes.

`total_dur`: the duration of the ornament notes plus the main note.

`tags`: the list of tags.
This might include a unique ID for the ornament and/or
a name for a group of ornaments.

`append_ornament()` adds notes to the score.
Each note is tagged with

* `lower`, `main`, or `upper`
* the ornament's tags

It also makes an 'ornament record' and adds it to a list in the score.
The record `r` contains:
```
r.t0: the start time
r.dur: the duration
r.pattern: the pattern
r.tags
```

## Adding nuance to ornaments

It's easy to add nuance to ornaments.
Suppose, for example, that in all ornaments tagged 'foo',
you want ornament notes to speed up by a factor of two during the ornament,
without changing its overall duration.
You could do this as follows:

```
for orn in filter(lambda x: 'foo' in x.tags, ns.ornaments):
    pft = sh_tempo('40 1/1 80')
    pft.normalize_dur()
    ns.tempo_adjust_pft(
        pft,
        x.t0,
        lambda n: 'foo' in n.tags,
        normalize = True
    )
```

## Shorthand notation

Scores with ornaments can be expressed using
[[shorthand score notation]] rather than the Python API.
