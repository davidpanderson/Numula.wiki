Numula provides two textual notations for describing volume changes over time:
one for continuous change, and one for accents.

In both cases, as with Numula's textual notation for scores, you can use
[* to denote iteration](Textual-score-notation#iteration)
and
[| to denote comments](Textual-score-notation#comments).

## Notating continuous volume change

```python
from nuance_notate import *
vol('pp 2/4 mf 4/4 pp')
```
denotes a volume change from pp to mf over 2 beats, them back to pp over 4 beats.
It's equivalent to
```python
[
    linear(pp, mf, 2/4),
    linear(mf, pp, 4/4)
]
```
Time intervals must be notated as N/M.
You can specify volume levels using the following symbols:
```
ppp = .15
pp = .4
p = .65
mp = .9
mf = 1.05
f = 1.3
ff = 1.55
fff = 1.8
```

Alternatively, you can specify levels directly; for example,
```python
vol('pp 2/4 mf 4/4 pp')
vol('.4 2/4 1.05 4/4 .4')
```
are equivalent.

```vol()``` returns a PFT that you can apply to a score using ```vol_adjust_pft()```:
```python
ns = Score()
...
pft = vol('pp 2/4 mf 4/4 pp')
ns.vol_adjust_pft(pft, 0)
```

Discontinuities are notated as

```python
vol('pp 2/4 mf ] mp 4/4 pp')
```
This means: go from pp to mf over 2 beats,
then from mp to pp over 4 beats.
The ```]``` means the volume at the boundary is
that of the first segment, i.e. ```mf```.
```[``` means use the volume of the second segment.
So the above is equivalent to
```python
[
    linear(pp, mf, 2/4, closed_end=True),
    linear(mp, pp, 4/4, closed_start=False)
]
```

By default, ```vol()``` generates linear segments.
You can also use exponential curves:

```python
vol('exp3.0 pp 2/4 mf linear 4/4 pp')
```
is equivalent to
```python
[
    exp_curve(3.0, pp, mf, 2/4),
    linear(mf, pp, 4/4)
]
```

## Notating accents

You can create a PFT to accent (or attenuate) notes at particular times as follow:
```python
accents('1.3 3/4 1.1 1/4')
```
This accents the downbeat of a 4/4 measure,
and adds a smaller accent to the 4th beat.
It's equivalent to
```python
[
    accent(1.3),
    unity(3/4),
    accent(1.1),
    unity(1/4)
]
```

```accents()``` returns a PFT that you can apply to a score using ```vol_adjust_pft()```: