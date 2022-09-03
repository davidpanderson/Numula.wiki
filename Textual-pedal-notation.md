Numula provides a textual notation for describing pedal changes over time.

As with Numula's textual notation for scores, you can use
[* to denote iteration](Textual-score-notation#iteration)
and
[| to denote comments](Textual-score-notation#comments).

This is implemented in a function ```pedal()```.
For example,
```python
pedal('- 1/4 + 1/8 + 1/4 - 4/4')
```
returns a PFT representing a sustain pedal that's
off for 1 beat, on for half a beat, momentarily lifted,
on for 1 beat, then off for 4 beats.