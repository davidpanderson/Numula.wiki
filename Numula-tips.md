
## Structuring nuance specifications

If you try to make a rendition that approximates a human performance
(or has a similar level of complexity)
you'll find that it takes a lot of thought, work, and time.
Here are some general guidelines:

### Tag notes based on nuance

For piano pieces, you'll probably want to tag the LH and RH.
You can also tag particular themes or motifs,
or any other grouping that you want to target.
The shorthand notation provides a ```<tag ... tag)``` feature for this purpose.

### Use multiple layers

It's generally a good idea to factor nuance into separate pieces;
this makes it easier to adjust things.
Numula's tempo and volume primitives are multiplicative,
so they layer naturally.
It doesn't hurt to have lots of layers - they don't have to be active all the time.
The important thing is have a framework where each nuance has a logical place,
and where you don't combine conceptually different nuances into one specification
(e.g. combining 1-measure swells with an 8-measure crescendo).

For example, for a piano piece you could divide volume control into:

* A PFT that varies the volume of both LH and RH over
8 to 32-measure time scales.
You can think of this as defining the overall volume:
```mf``` means the volume is centered at mf.

* A PFT that varies both LH and RH over shorter time scales (1-4 measures).
This can be used, for example, to add a "hairpin" to a phrase.
It's a volume adjustment: mp means softer than the overall volume, mf means louder.

* For each hand, a PFT that defines volume fluctuations,
generally on short time scales, that are specific to that hand.

* For each hand, an accent PFT that emphasizes notes.

Depending on the piece, you might use even more layers.

For timing You could use:

* A PFT that defines overall tempo,
usually at the time scale of 2+ measures.
* A PFT that defines fluctuations:
pauses (before and after beats)
and accel/rit at the 1 measure time scale.
These is where you would specify phrase endings.

For pedal you could use:

* A shorthand PFT for the MIDI sustain pedal.
* For each hand, a PFT for virtual sustain pedal.



## Efficiency

PFTs are inherently efficient.
When you apply a PFT (say, with ```tempo_adjust_pft()```),
Numula scans the score until it reaches the start time of the PFT;
then it traverses the score and the PFT in parallel,
and stops when the end of one of them is reached.

Many of the non-PFT nuance functions do a traversal of the time-ordered notes in a score.
For example, ```pause_after()``` scans the score until it reaches the time of the pause,
then adjusts the start times of all the subsequent notes.
If the score has lots of notes and you use lots of nuance functions,
it's possible that performance could become an issue
(although modern computers are so fast that this is unlikely).



Another possible way to increase efficiency (not currently implemented)
would be to let you apply nuance
to separate sections of a score, then combine them.