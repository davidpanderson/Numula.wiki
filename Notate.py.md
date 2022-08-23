The ```notate``` module lets you specify notes and chords in a compact textual format.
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

The notation is designed for sequential notes and chords.
For pieces with multiple parallel parts,
you can encode each part separately, then combine them in parallel.

The notation is as follows:

## Durations

```
1/4, 3/16 etc.
```
Sets the "current duration" to the given fraction of a 4/4 measure.
I.e. 1/4 is a quarter note.
In this context, "duration" is both the sounding time of the note
and the interval to the next note.
You can change the sounding time later using [articulation functions](https://github.com/davidpanderson/Numula/wiki/Nuance.py#articulation).

## Notes: relative pitch

```
c, c-, c+, -c, ++c
```
Generates a note of the given pitch class (A to G, but the notation uses lower case).
If the pitch name is followed by one or more -'s or +'s, it is flatted or sharped accordingly.
The octave is chosen to be closest to the "current pitch" -
that is, the pitch of the previous note.
In the case of a tritone, the higher pitch is used.
This can be overridden by adding -'s or +'s before the pitch name: - means the next instance below the previous pitch,
-- means an octave below that, and so forth.
At the start of each string, the current pitch is middle C.

## Notes: absolute pitch
```
c5 or c5+
```
Generate a note with the given pitch,
specified by the pitch class (a..g), the octave (5 is the octave that starts at middle C)
and optional accidentals as above.

## Set the current pitch

```
#c5
```
Set the current pitch to the given value (middle C in this case).
Don't generate anything.

## Rests

```
.
```
Generates a rest of the current duration.

## Chords

```
[ ... ]
```
Generate a chord; the notes specified within [] have
the same start time, and the current duration.
You can specify a duration within a chord;
the following notes have that duration.
For example,
```
1/4 c [d f 1/2 a] g
```
produces a quarter-note C, a quarter-note D/F/A chord, and a quarter-note G.
The A is held for 2 beats, i.e. over the G.

## Moving back in time

```
_
```
(Underscore): Subtract the current duration from the current time;
i.e. back up by that amount.
This is handy for cases where notes overlap.


## Tags

```
(tag
```
Add "tag" to the set of tags added to subsequent notes.
```
tag)
```
Remove "tag" from this set.

## Iteration

```
*4 ... *
```

Repeat the given section 4 times (or whatever number is given).
The iteration is textual; if you say

```
*4 c c+ *
```

the notes will keep going up.

This construct can be nested.

## Comments

```
|x
```

(Pipe character followed by any text).  This is a comment.
You can use this - for example - to mark measure boundaries.

## Octaves

```
par-12 ... par
```
For each note specified in the given section,
a second note will be created at the given pitch offset
(in this case, one octave down).
This construct can be nested; e.g. to notate double octaves:

```
par-12 par-24 par-36 ... par par par
```

The additional notes don't change the "current pitch".

## Sustain pedal

```
+p ... -p
```

A "virtual sustain pedal" will be applied to the notes between ```+p``` and ```-p```.
They will continue to sound (at least) until the time of the ```-p```.
This applies only to notes in this ```n()``` call.
The construct cannot be nested.

# Entering long scores

Entering long scores can be tedious and error-prone.
Some tips:

* Break the piece up vertically in a systematic way,
and encode each part in a different ```n()``` call.
For a piano piece this might be the left and right hands.
If there's a little non-sequential stuff,
use ```_``` (move backward in time) to represent it.
If there's a lot (e.g. multiple fugue voices per hand)
use multiple ```n()``` calls.

* Use frequent comments marking the measures, e.g. ```|100``` for measure 100.
This will make it easier to find problem notes.

* Break the piece up horizontally into sections,
with each section in different ```n()``` calls.
This is especially useful if there are repeats.

* As you're entering the notes in each section,
stop frequently to listen to what you have so far.
It's a lot easier to debug this way.

Debugging has two phases: fixing syntax errors, and fixing wrong notes.
A syntax error produces output like
```
context: 
f -a- c f 5/16   a-   1/16 -c f a- c 
Traceback (most recent call last):
  File "C:/Users/davea/Documents/Personal/Music/Numula/app57.py", line 222, in <module>
    main()
  File "C:/Users/davea/Documents/Personal/Music/Numula/app57.py", line 216, in main
    ns = make_score()
  File "C:/Users/davea/Documents/Personal/Music/Numula/app57.py", line 162, in make_score
    rh_300_end = n(' \
  File "C:\Users/davea/Documents/Personal/Music/Numula\notate.py", line 258, in n
    check_pitch(items, i, pitch, ns.cur_time)
  File "C:\Users/davea/Documents/Personal/Music/Numula\notate.py", line 173, in check_pitch
    raise Exception('illegal pitch %d at time %f'%(pitch, time))
Exception: illegal pitch 128 at time 32.750000
```
The stack traces shows where the error happened in the code.
The ```context:``` shows the token where the error happened,
and 5 tokens on either side.
This is generally sufficient for locating it in the notation string.