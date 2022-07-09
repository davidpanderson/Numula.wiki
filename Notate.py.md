This module lets you specify sequential notes and chords in a compact textual format.
```python
n(string, tags=[])
```
returns a ```NoteSet``` specified by the given string,
with all the notes optionally tagged.

For example,
```python
n('1/4 c d e')
```
returns a ```NoteSet``` object consisting of quarter-note (middle) C, D and E.

The notation is as follows:
```python
1/4, 3/16 etc.
```
Sets the "current duration" to the given fraction of a 4/4 measure.
I.e. 1/4 is a quarter note.
In this context, "duration" is both the sounding time of the note
and the interval to the next note.
You can change the sounding time later using articulation functions.
```python
c, c-, c+, -c, ++c
```
Generates a note of the given pitch class (A to G, but the notation uses lower case).
If the pitch name is followed by one or more -'s or +'s, it is flatted or sharped accordingly.
The octave is chosen to be closest to the previous pitch
(in the case of a tritone, the higher pitch is used).
This can be overridden by adding -'s or +'s before the pitch name: - means the next instance below the previous pitch,
-- means an octave below that, and so forth.
At the start of each string, the current pitch is middle C.

```python
.
```
Generates a rest of the current duration.
```python
[ ... ]
```
Generate a chord; the notes specified within [] have
the same start time, and the current duration.
You can specify a duration within a chord;
the following notes have that duration.
For example,
```python
1/4 c [d f 1/2 a] g
```
produces a quarter-note C, a quarter-note D/F/A chord, and a quarter-note G.
The A is held for 2 beats, i.e. over the G.
```python
_
```
(Underscore): Subtract the current duration from the current time;
i.e. back up by that amount.
This is handy for cases where notes overlap.
```python
(tag
```
Add "tag" to the set of tags added to subsequent notes.
```python
tag)
```
Remove "tag" from this set.
