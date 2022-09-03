The ```nscore``` module lets you create data structures representing musical scores,
and write them to MIDI files.

# class Note

Represents a note, with a specified start time, duration, pitch, and volume.
```python
from nscore import *
n = Note(time, dur, pitch, vol, tags=[])
```
Creates a Note object.  Parameters:

 * **time**: The note's start time in "score units"
in which 1 is the duration of a 4/4 measure;
i.e. a quarter note is 0.25.
The default tempo is 60 quarters per second.
 * **dur**: The note's duration (i.e. the time it sounds) in score units.
 * **pitch**: The note's pitch in the MIDI scale (0..127, 60 = middle C).
 * **vol**: The note's volume, 0..1
 * **tags**: An optional list of text "tags";
these can be used used by [nuance functions](https://github.com/davidpanderson/music/wiki/Nuance.py) to select groups of notes.

If you're entering a score, you typically don't create Note objects directly.
Instead, use a [textual notation](https://github.com/davidpanderson/music/wiki/Notate.py) that
creates them for you.

# class Score

Represents a set of notes, pedal applications, and measures.
```python
ns = Score(scores = [])
```
Creates a Score.  The given scores are inserted into it, all starting at time 0.
```python
ns.insert_note(Note)
```
Add the given note to the score.
```python
ns.done()
```
Call this when you're done adding things.
```python
ns.write_midi(filename)
```
Generate a MIDI file for the score.

We can now create some music:
```python
from nscore import *
import random

ns = Score()
for i in range(200):
    pitch = random.randrange(40, 80)
    time = random.uniform(0, 10)
    dur = random.uniform(.1, 1)
    vol = random.uniform(.1, .8)
    ns.insert_note(Note(time, dur, pitch, vol))
ns.done()
ns.write_midi("random.midi")
```
This plays 200 notes randomly spaced over 40 seconds
(10 4-beat measures at quarter=60),
with random duration, pitch, and volume.

[Listen](https://continuum-hypothesis.com/numula/random.mp3)

Other members of Score:
```python
ns.append_note(note)
```
A Score has a "current time", initially zero.
append_note() adds a note starting at that time.
It doesn't change the current time.
```python
ns.advance_time(dt)
```
Adds dt to the current time.
dt may be positive or negative.
```python
ns.insert_score(score, t=0, tag=None)
```
Merge another Score into this one, starting at time t.
The notes, pedals, and measure boundaries are added to this Score,
with t added to their start times.
If "tag" is specified, tag the added notes.
```python
noteset.append_score(score, tag=None)
```

Append the given Score to this one.
If "tag" is specified, tag the added notes.

If "score" is a list of Score objects,
insert all them into this Score,
starting at the current time.
Then advance the current time by the duration of the longest Score.

```python
ns.set_tempo(144)
```
Set the tempo to 144 beats per minute.
Do this before calling done().
This specifies a single tempo for the entire piece.
If you want to vary the tempo within the piece, don't use this;
use the [nuance functions](https://github.com/davidpanderson/music/wiki/Nuance.py) instead.

```python
ns.tag(t)
```

Add the given tag to all notes in the score.

```python
print(ns)
```
prints the score's notes and measure boundaries in human-readable form.

# class Measure

Represents a measure (i.e. a metric unit).
```python
m = Measure(t, dur, type)
```
 * **t**: start time of the measure
 * **dur**: duration of the measure
 * **type**: a string of your choosing describing the metric structure of the measure.

For example:
```python
Measure(0, '2+2+3/8')
```
could represent a measure of 2+2+3 eighth notes, starting at time 0.

Measures are optional.
They provide a framework for nuance based on position in the measure.
For example:
```python
vol_adjust(ns, 0.9, lambda n: n.measure_type=='4/4' and n.measure_offset in [1, 2, 3])
vol_adjust(ns, 0.8, lambda n: n.measure_type=='4/4' and n.measure_offset not in [0, 1, 2, 3])
```
attenuates the volume of notes in 4/4 measures based on their position:

 * The downbeat is not attenuated
 * The 2nd, 3rd, and 4th beats are attenuated by .9
 * Other notes are attenuated by .8

```python
ns.insert_measure(m)
```
Add a Measure object to a Score.

```python
ns.append_measure(duration, type)
```
Append a measure of the given duration and type to a Score.

# class Pedal

Represents an application of the sustain or sostenuto pedal.
```python
p = Pedal(time, dur, level=1, sostenuto=False)
```
Parameters:

 * **time**: when the pedal is depressed.
 * **dur**: how long the pedal remains depressed.
 * **level**: the level of sustain (0 to 1).  Specifies half-pedaling of different levels.
 * **sostenuto**: if set, simulate the sostenuto (middle) pedal.
  Notes that are sounding when the pedal is depressed
  continue to sound until the pedal is released.

To add a pedal application to a Score:

```python
ns.insert_pedal(pedal)
```
