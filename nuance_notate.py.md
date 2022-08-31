# Textual notation of nuance

Numula's PFT (piecewise function of time) mechanism is powerful
but can involve a lot of typing.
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

## Notating continuous volume change

```
vol('pp 2/4 mf 4/4 pp')
```
denotes a volume change from pp to mf over 2 beats, them back to pp over 4 beats.
It's equivalent to
```
[
    linear(pp, mf, 2/4),
    linear(mf, pp, 4/4)
]
```

Discontinuities

Other primitives

## Notating accents

## Notating tempo change