## Volume representation

```python
from numula.vol_names import *
```

In Numula, the volume (loudness) of a note is represented by floating point 0..1 (soft to loud).
This is mapped linearly to MIDI 2..127
(on Pianoteq, 1 doesn't sound for some reason).
Initially, the volume of all notes is 0.5.

Adjustments to volume levels are represented by multiplicative factors;
.5 reduces the volume by half.
Using factors >1 can result in levels > 1;
if this happens you get a warning message
and the volume is capped at 127 on conversion to MIDI.

Because adjustments are multiplicative,
you can freely use multiple layers of adjustment,
and the order doesn't matter.

These constants are defined; you can change them if you like (see below).

```python
pppp    = .05
pppp_   = .10
_ppp    = .16
ppp     = .23
ppp_    = .30
_pp     = .38
pp      = .45
pp_     = .52
_p      = .60
p       = .67
p_      = .74
_mp     = .82
mp      = .89
mp_     = .96
mm      = 1
_mf     = 1.04
mf      = 1.11
mf_     = 1.18
_f      = 1.26
f       = 1.33
f_      = 1.40
_ff     = 1.48
ff      = 1.55
ff_     = 1.62
_fff    = 1.68
fff     = 1.77
fff_    = 1.84
_ffff   = 1.92
ffff    = 1.99
```
Volume control typically involves multiple "layers" of adjustment:

* The first layer maps note volumes from their initial value of .5
to the (0 .. 1) range.

* Subsequent layers adjust the volume.
For example,
```mf``` adds a slight accent and ```mp``` a slight attenuation,
regardless of the note's current volume.
```mm``` leaves the volume fixed.

## Varying volume over time

You can scale the volume of some or all notes in a ```Score``` using a PFT.
The value of the PFT is a multiplicative factor as described above.
The PFT segments are typically ```Linear``` or ```ExpCurve```.
An additional PFT primitive is available:

```python
Accent(value)
```

This specifies the value of the PFT at the current time.
It overrides the "closed" attributes of the previous and following segments.

Note: Numula provides a
[compact textual notation](Textual-volume-notation)
for defining volume-control PFTs.
This is usually more convenient than the function calls described here.

To apply a volume PFT to a ```Score```:

```python
ns.vol_adjust_pft(pft, t0=0, pred=None)
```

This scales the volume of the selected notes starting at t0;
i.e. the scale factor for note N is the value of PFT at (N.time - t0).

For example:

```python
ns.vol_adjust_pft(
    [
        Linear(pp, ff, 4/4),
        Linear(f, p, 4/4, closed_start=False)
    ], pred=lambda n: 'rh' in n.tags
)
```

scales the volume of right-hand notes based on a PFT
that goes from pp to ff over one measure,
then f to p over another measure.

## Note-level volume adjustment

To adjust the volume of a set of notes:

```python
ns.vol_adjust(factor, selector=None)
```

where ```factor``` is a multiplicative adjustment factor
and ```selector"``` is a note selector function.

For example, the following "voices" to the top and bottom:
it scales middle notes by .7 and bottom notes by .9.

```python
ns.vol_adjust(.7, lambda n: 'top' not in n.tags and 'bottom' not in n.tags)
ns.vol_adjust(.9, lambda n: 'bottom' in n.tags)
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
## Setting (rather than adjusting) volume

The mechanisms described above all involve multiplicative adjustments,
making it possible to freely layer adjustments.
However, in some cases you might want to explicitly set note volumes.
To allow this, the functions ```vol_adjust_pft()```, ```vol_adjust()``` and ```vol_adjust_func()```
take an optional boolean ```vol_set``` parameter.
If ```True```, the adjustment value (of the PFT, argument, or function value respectively)
is assigned to the note volume
(after dividing by two to map the 0..2 range to 0..1).

If the adjustment value is negative, the note volume is not changed.
This lets you define PFTs that set note volumes during some time periods,
and leave other notes unchanged.

Setting note volumes in this way is typically (but not necessarily)
done after multiplicative changes.

## Random volume perturbation

```python
ns.v_random_uniform(min, max, pred=None):
ns.v_random_normal(stddev, max_sigma, pred=None):
```

These functions scale the volumes of selected notes by a random amount.
For ```v_random_uniform()```, the scale factor is chosen from a uniform distribution between ```min``` and ```max```.
For ```v_random_normal()```, the scale factor is chosen from a normal distribution with mean one
and the given standard deviation.
Factors with sigma > max_sigma are not used.

## Redefining volume constants

To redefine the volume constants:
```python
import numula.vol_name
numula.vol_name.mp = .85
```

Do this before importing ```notate_nuance```.