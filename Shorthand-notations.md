Describing a substantial piece of music - the score and the associated nuance - can require a tremendous amount of information.
Numula lets you represent this information in Python,
as function calls and data structure declarations.
But this involves huge amounts of typing.

To reduce typing, Numula lets you encode the same information in several "shorthand" notations.

For example, instead of
```python
ns = Score()
ns.append_note(Note(60, 0, .25))
ns.append_note(Note(62, .25, .25))
ns.append_note(Note(64, .5, .25))
```
you can write
```python
ns = n('c d e')
```

Shorthand notations are available for:

* [Scores](Shorthand-score-notation) (as in the above example)
* [Volume control](Shorthand-volume-notation)
* [Timing control](Shorthand-timing-notation)
* [Pedal control](Shorthand-pedal-notation)

The notation is different in each of these cases.
However, all of the notations share the following features:

## Iteration

```
*4 ... *
```

Repeat the given section 4 times (or whatever number is given).

This construct can be nested.

## Substitution

If, in a shorthand string, you write
```
... <foo> ...
```
then 'foo' will be evaluated in the Python interpreter,
and the result will be substituted for ```<foo>```.

Typically "foo" is a variable containing another shorthand string.
For example,

```python
cmaj = '[c5 e g]'
ns = n('<cmaj> f e <cmaj> a b <cmaj>')
```
denotes 3 C major chords, separated by different notes.

## Comments

```
|x
```

(Pipe character followed by any text).  This is a comment, and is ignored.
You can use this - for example - to mark measure boundaries.
For example:
```python
ns = n(' \
    |m1 c d e f e d c e \
    |m2 a g f e d e f g \
    |m3 ... \
')

This is very useful in long pieces for keeping track of where you are.

