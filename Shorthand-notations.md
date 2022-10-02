Describing a substantial piece of music - the score and the nuance - can involve lots of information.
Numula lets you represent this information as Python
function calls and data structure declarations,
but this can involve huge amounts of typing.

To reduce typing, Numula lets you encode the same information in several "shorthand" notations -
character strings that are parsed and converted to data structures.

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
However, all the notations share the following features:

## Iteration

```
*4 ... *
```

Repeats the given section 4 times (or whatever number is given).

This construct can be nested.

## Substitution

Python has two ways to do substitution in strings.
These are handy for shorthand strings;
they let you "factor out" parts of shorthand strings that occur repeatedly.

For example, consider
```python
vol('pp 2/4 mf 2/4 pp 4/4 mf 4/4 pp')
```
This defines a pair of swells from pp to mf and back, over 4 and 8 beats.
Suppose you want to have it go from ppp instead of pp.
You'd have to manually change the 3 occurrences of pp.

Instead, you can use Python's string format mechanism:
```python
vel('{v0} 2/4 {v1} 2/4 {v0} 4/4 {v0} 4/4 {v1}'.format(v0='pp', v1='mf'))
```

Now you can change the limits of the swells all at once.

Another way is to use Python's f-string mechanism:
```python
v0 = 'pp'
v1 = 'mf'
vol(f'{v0} 2/4 {v1} 2/4 {v0} 4/4 {v0} 4/4 {v1}')
```

This is a bit more powerful: the text within {} is interpreted as Python code;
it can have expressions, function calls, etc.

You can also use substitution to reduce typing, e.g.
```python
cmaj = '[c5 e g]'
ns = n(
    f'{cmaj} f e {cmaj} a b {cmaj}'
)
```
denotes 3 C major chords, separated by different notes.

## Measure numbers

For long shorthand strings, it's handy to include measure numbers,
which are denoted
```
|n
```
For example:
```python
ns = n(' \
    |1 1/8 c d e f e d c e \
    |2 a g f e d e f g \
    |3 ... \
')
```

When you want to fix or change something,
this makes it easy to find it in the string.

## Measure number checking

Measure numbers can also be used to check timing correctness.
Consider the following shorthand description of a volume function:
```
    rhv = vol(' \
        |20 *2 *3 ppp 3/4 p 1/4 ppp * 2/4 p 2/4 ppp * \
        |36 *2 [ pp 8/4 p * \
        |44 [ pp 6/4 p 2/4 pp 4/4 pp \
        |50 \
    ', mdur=2/4)
```
This involves a lot of time intervals (denoted 3/4, 1/4 etc.).
If you mistakenly omitted or added one of them,
the function would be out of phase from that point on.
This type of error can be difficult to track down.

To help locate such errors, Numula keeps track of the sum of the time intervals.
Each time it sees a measure number it checks that the sum of times
matches the number of measures.
To do this it needs to know the duration of a measure;
this is specified by the ```mdur``` argument.

Timing errors are reported as:
```
Traceback (most recent call last):
  ...
  File "C:\Users\davea\Documents\Personal\Music\Numula\notate_nuance.py", line 91, in vol
    comment(t, dt, mdur)
  File "C:\Users\davea\Documents\Personal\Music\Numula\notate.py", line 105, in comment
    raise Exception('Inconsistent measure number: %f != %f'%(m1, m2))
Exception: Inconsistent measure number: 44.000000 != 44.250000
```

To use this, you must specify the starting measure number
(20 in the above example) before any time intervals.
You should also include a final measure number, following the last time interval.

## Comments
If a pipe character is followed by non-numeric text,
or is used without a ```mdur``` argument, it is treated as a comment and is ignored.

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