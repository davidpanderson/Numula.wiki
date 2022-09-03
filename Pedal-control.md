Software piano synthesizers typically provide access (via MIDI)
to three "pedals":

* The sustain pedal lifts the dampers so that notes continue to sound
after the key is released, and strings vibrate sympathetically.

* The sostenuto pedal lifts the dampers of notes whose keys are down
at the time the pedal is depressed.

* The soft pedal lowers the volume and/or softens the timbre of all notes.

Some synthesizers (including PianoTeq) support partially lowering a pedal;
for example, a half-lowered sustain pedal only partly damps the strings.

## Low-level pedal control

The pedal types are represented by:

```python
pedal_sustain = 64
pedal_sostenuto = 66
pedal_soft = 67
```
The class ```PedalUse``` represents an application of a pedal.

```python
p = PedalUse(time, dur, level=1, pedal_type=pedal_sustain)
```
Parameters:

 * **time**: when the pedal is depressed.
 * **dur**: how long the pedal remains depressed.
 * **level**: the level of sustain (0 to 1).  Specifies half-pedaling of different levels.
 * **pedal_type**: specifies the pedal.

To add a pedal application to a ```Score```:

```python
ns.insert_pedal(pedal)
```

## Pedal control with a PFT

It's usually more convenient to specify pedal control using a PFT.
The segments of such a PFT are of the class
```python
PedalSeg(dur, level=1, pedal_type=pedal_sustain)
```
The parameters are the same as for ```PedalUse```;
the start time is not specified.

When a segment ends, the corresponding pedal is lifted.
If there are consecutive sustain pedal segments,
the pedal is momentarily lifted, then lowered again.
These both happen before any note starts at that time.

A segment with level=0 means that no pedals are depressed.

## Virtual sustain pedal

```python
ns.sustain(t0, t1, pred)
```

Change the duration of selected notes starting between ```t0``` and ```t1```
so that they end at ```t1```.
This is like a sustain pedal that is selective in the sense
that it applies to some notes and not others.
