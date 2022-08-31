# Textual notation of nuance

Numula's PFT (piecewise function of time) mechanism is powerful,
but it can involve a lot of typing.
To address this, Numula provides compact textual notations
for several types of PFTs.

These notations are analogous to Numula's
[textual score notation](wiki/notate.py).
They share the following features:

```
*2 ... *
```
denotes iteration (twice, in this case).  This can be nested.

```
|xxx
```
is a comment (for example, measure number).

## Notating volume

```python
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

## Notating tempo

```python
tempo('60 8/4 80 4/4 60')
```
defines a tempo that various linearly from 60 to 80 BPM over 8 beats,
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

You can add pauses (Dirac deltas in the PFT):
```python
tempo('60 8/4 80 p.03 4/4 60')
```
The ```p.03``` adds a pause of .03 seconds at the 8-beat mark.
The pause goes before notes that start then.
To put the pause after these notes, use ```.03p```.

By default, ```tempo()``` uses linear segments.
You can also use exponential curves:
```python
tempo('exp3.0 60 8/4 80 linear 4/4 60'
```
specifies a exponential with curvature 3, followed by a linear change.