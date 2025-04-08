## MIDI pedals

Software piano synthesizers typically provide access (via MIDI)
to three "pedals":

* The sustain pedal lifts the dampers so that notes continue to sound
after the key is released, and strings vibrate sympathetically.

* The sostenuto pedal lifts the dampers of notes whose keys are down
at the time the pedal is depressed.

* The soft pedal lowers the volume and/or softens the timbre of all notes.

Some synthesizers (including Pianoteq) support partially lowering a pedal;
for example, a half-lowered sustain pedal only partly damps the strings.

The MIDI pedal types are represented by:

```python
PEDAL_SUSTAIN = 64
PEDAL_SOSTENUTO = 66
PEDAL_SOFT = 67
```
The class `PedalUse` represents an application of a pedal.

```python
from numula.nscore import *

p = PedalUse(time: float, dur: float, level=1, pedal_type=PEDAL_SUSTAIN)
```
Parameters:

 * **time**: when the pedal is depressed.
 * **dur**: how long the pedal remains depressed.
 * **level**: the level of pedal depression (0 to 1).  Lets you specify half-pedaling.
 * **pedal_type**: specifies the pedal type.

To add a pedal application to a `Score`:

```python
Score.insert_pedal(pedal: PedalUse)
```

## Virtual sustain pedal

In addition, Numula provides a "virtual sustain pedal" feature
that is like the MIDI sustain pedal except that affects only a subset of notes.
For example, the pedal can apply to the LH but not the RH.

To use a virtual sustain pedal:

```python
Score.sustain(t0: float, t1: float, selector: Selector=None)
```

For each selected note starting at `t0` or later:
if the end time is before `t1`,
change the duration so that the end time is `t1`.

## Pedal control with a PFT

You can control MIDI pedals or virtual sustain pedals using a PFT.
The segments of such a PFT are of the class
```python
PedalSeg(dur: float, level: float=1., pedal_type=PEDAL_SUSTAIN)
```
The parameters are the same as for `PedalUse`.
Start times is not specified;
they are the sum of previous durations.

When a segment ends, the corresponding pedal is lifted.
If there are consecutive sustain pedal segments,
the pedal is momentarily lifted, then lowered again.
These both happen before any note starts at that time.

A segment with level=0 means that no pedals are depressed.

Note: these PFTs can be created using a
[shorthand notation](Shorthand-pedal-notation),
which is usually the easiest way.

When such a PFT is used to control the virtual sustain pedal,
`pedal_type` is ignored and `level` is 0 or 1.
To apply such a PFT to a `Score`:
```python
Score.vsustain_pft(pft: PFT, t0: float=0, selector:Selector=None)
```
`t0` is the score start time, and `selector` selects affected notes.

To apply a PFT for MIDI pedal to a `Score`:
```python
Score.pedal_pft(pft: PFT, t0: float=0)
```

Pedal operations on a `Score` must precede any timing adjustments.
