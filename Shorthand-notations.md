Describing a substantial piece of music - the score and the associated nuance - can involve a tremendous amount of information.
Numula lets you represent this information in Python,
as function calls and data structure declarations.
But this can involve huge amounts of typing.

To reduce typing, Numula lets you encode the same information in several "shorthand" notations.
These are character strings that are parsed and converted to data structures.

For example, instead of
```python
ns = Score()
ns.append_note(Note(60, 0, .25))
ns.append_note(Note(62, .25, .25))
ns.append_note(Note(64, .5, .5))
```
you can write
```python
ns = n('c d 1/2 e')
```
These produce identical ```Score``` objects.

Numula provides shorthand notations for:

* [Scores](Shorthand-score-notation) (as in the above example)
* [Volume control](Shorthand-volume-notation)
* [Timing control](Shorthand-timing-notation)
* [Pedal control](Shorthand-pedal-notation)

The notation is different in each case.
However, the notations share the following features:

## Iteration

```
*4 ... *
```

Repeats the given section 4 times (or whatever number is given).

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

"foo" doesn't have to be a variable;
it can be any expression that evaluates to a shorthand string -
for example, a function call.

## Comments

```
|x
```

A pipe character followed by any text is ignored.
You can use this - for example - to denote measure boundaries.
For example:
```python
ns = n(' \
    |1 c d e f e d c e \
    |2 a g f e d e f g \
    |3 ... \
')
```

This is very useful in long pieces for keeping track of where you are.

## Syntax error reporting

Each shorthand notation is like a mini programming language,
and there can be syntax errors.
Such an error produces output like
```
error in shorthand: - 1/4 + 1/8 + * 1/4 - 4/4 
Traceback (most recent call last):
  File "C:\Users\davea\Documents\Personal\Music\Numula\test_nuance.py", line 127, in <module>
    test_ped()
  File "C:\Users\davea\Documents\Personal\Music\Numula\test_nuance.py", line 123, in test_ped
    ns.pedal_pft(pedal('- 1/4 + 1/8 + * 1/4 - 4/4'))
  File "C:\Users\davea\Documents\Personal\Music\Numula\notate_nuance.py", line 241, in pedal
    items = expand_iter(items)
  File "C:\Users\davea\Documents\Personal\Music\Numula\notate.py", line 52, in expand_iter
    raise Exception('unmatched *')
Exception: unmatched *
```
The first line shows the token where the error happened (in red, not shown here),
and 5 tokens on either side.
This is hopefully sufficient for locating it in the notation string.
The stack trace shows where the error happened in the code.