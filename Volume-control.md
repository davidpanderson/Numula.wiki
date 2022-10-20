## Volume representation

```python
from numula.vol_names import *
```

The volume level of a note is represented by floating point 0..1 (soft to loud).
This is mapped linearly to MIDI 2..127
(on Pianoteq, 1 doesn't sound for some reason).
Initially, the volume of all notes is 0.5.

Adjustments to volume levels are represented by multiplicative factors;
.5 reduces the volume by half.
Using factors >1 can result in levels > 1;
these levels are capped at 127 on conversion to MIDI.

Because adjustments are multiplicative,
you can freely use multiple layers of adjustment,
and the order doesn't matter.

These constants are defined; you can change them if you like.

```python
pppp    = .01
pppp_   = .08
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
These values can be used in two different ways:

* In the first "layer" of volume adjustment
(which typically sets overall volume)
they map note volumes from their initial value of .5
to the (0 .. 1) range.

* In subsequent layers, for example,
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
and the given standard deviation.
Factors with sigma > max_sigma are not used.
