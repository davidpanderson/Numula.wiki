This provides a way to specify sequential notes and chords in a compact textual format.
The function

    n(string)

returns a list of Notes specified by the given string, in the following notation:

    1/4, 3/16 etc.

Sets the current duration to the given fraction of a 4/4 measure.
I.e. 1/4 is a quarter note.
In this context, "duration" is both the sounding time of the note
and the interval to the next note.
You can change the sounding time later using articulation functions.

    C, C-, C+, -C, ++C

Generates a note of the given pitch class (A..G).
If the pitch name is followed by one or more -'s or +'s, it is flatted or sharped accordingly.
The octave is chosen to be closest to the previous pitch
(in the case of a tritone, the higher pitch is used).
This can be overridden by putting -'s or +'s before the pitch name.
- means the next instance below the previous pitch,
-- means the octave below that, and so forth.
At the start of each string, the current pitch is middle C.

    .

Generates a rest of the current duration.

    [ ... ]

Generate a chord; the notes specified within [] are generated
with the same start time, and the current duration.
You can specify a duration within a chord;
the following notes have that duration.
For example,

    1/4 c [d f 1/2 a] g

produces a quarter-note C, a quarter-note D/F/A chord, and a quarter-note G.
The A is held for 2 beats, i.e. over the G.

    _

Subtract the current duration from the current time;
i.e. back up by that amount.
This is handy for cases where notes overlap.

    (tag

Add "tag" to the set of tags added to subsequent notes.

    tag)

Remove "tag" from this set.