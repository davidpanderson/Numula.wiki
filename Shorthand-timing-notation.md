Numula provides a shorthand notation for controlling timing.

As with Numula's other shorthand notations, you can use
[iteration, substitution, and measure-number checking](Shorthand-notations).

For example:

```python
from numula.notate_nuance import *

tempo('60 8/4 80 4/4 60')
```
defines a tempo that varies linearly from 60 to 80 BPM (beats per minute) over 8 beats,
then back to 60 over 4 beats.
This returns a PFT that you can apply to a score using ```tempo_adjust_pft()```:
```python
ns = Score()
...
pft = tempo('60 8/4 80 4/4 60')
ns.tempo_adjust_pft(pft, 0)
```

The tempo function can have discontinuities:
```python
tempo('60 8/4 80 90 4/4 60')
```
defines a tempo that varies linearly from 60 to 80 BPM over 8 beats,
then from 90 to 60 over 4 beats.
Unlike volume, closure is irrelevant.

By default, ```tempo()``` uses linear segments.
You can also use [exponential curves](Piecewise-functions-of-time#exponential-primitives):
```python
tempo('exp3.0 60 8/4 80 linear 4/4 60'
```
specifies a exponential with curvature 3, followed by a linear change.

## Pauses

You can add pauses (Dirac deltas in the PFT):
```python
tempo('60 8/4 80 .03p 4/4 60')
```
The ```.03p``` adds a pause of .03 seconds at the 8-beat mark.
The pause goes before notes that start then.
To put the pause after these notes, use ```p.03```.

You can have pauses both before and after the beat;
this is denoted ```.02p.03```.

A tempo PFT may contain a mixture of continuous changes and pauses.
It may be convenient to put all the pauses in a separate PFT,
with no continuous changes (i.e. a constant tempo of 60).
This can be notated compactly as follows:

```python
tempo('.2p 4/4 . . p.1 .')
```

This defines a PFT consisting of a .2-second pause,
two 4/4 measures of no change, a .1-second pause, and another measure of no change.