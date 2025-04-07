Numula provides a shorthand notation for describing pedal changes over time.
As with Numula's other shorthand notations, you can use
[iteration, substitution, and comments](Shorthand-notations).
This shorthand is implemented in a function `sh_pedal()`:

```python
from numula.notate_nuance import *

sh_pedal(string, mdur=None, pedal_type=PEDAL_SUSTAIN);
```
`mdur`: measure duration, for [timing correctness checking](Shorthand-notations#measure-number-checking).

`pedal_type`: `PEDAL_SUSTAIN`, `PEDAL_SOSTENUTO`, or `PEDAL_SOFT`.

For example,
```python
from notate_nuance import *

pft = sh_pedal('- 1/4 + 1/8 + 1/4 - 4/4')
```
returns a PFT representing a pedal that's
off for 1 beat, on for half a beat, momentarily lifted,
on for 1 beat, then off for 4 beats.
(You can omit the 2nd '+' if you want).

You can apply this PFT as a
[virtual sustain pedal](Pedal-control#virtual-sustain-pedal) using
```python
ns.vsustain_pft(pft, t0: float, selector: Selector = None)
```
or as a MIDI pedal (soft, sostenuto, or sustain) using

```python
ns.pedal_pft(pft, t0: float)
```
