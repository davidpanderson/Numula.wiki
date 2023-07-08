## Pitch sets

A 'pitch set' is a set of pitches that's invariant
under shifting by an octave.
Examples include scales and chords.
This is implemented by two classes.
Class ```PitchOffs``` represents a set of pitch offsets (0.11)
and an optional set of 'weights'.
```
p = PitchOffs(offsets, weights=None)
```
For example,
```
maj_triad = PitchOffs([0, 4, 7])
```
represents a major triad.

Class ```PitchSet``` represents
the set of pitches of the form
```
root + offset + n*12
```
where ```offset``` is an element of a given ```PitchOffs``` object
and ```n``` is an integer.

For example:
```
c_maj_triad = PitchSet(maj_triad, 60)
```
is the set of all pitches that are part of a C major triad.

```
PitchSet.rnd_uniform(lo, hi)
```
returns a pitch in the given set
between ```lo``` and ```hi``` inclusive
(or -1 if there are none).
The note is chosen randomly from this set,
with probabilities proportional to the ```weight``` values
of the underlying ```PitchOffs``` object.

```
PitchSet.next_above(p)
```
returns the lowest pitch in the set that is greater than ```p```
(or -1 if there is none).

```
PitchSet.next_below(p)
```
returns the lowest pitch in the set that is less than ```p```
(or -1 if there is none).