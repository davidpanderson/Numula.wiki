Using Numula to create a rendition that approximates a human performance
(or has a similar level of complexity)
takes a lot of thought, work, and time.
Here are some general guidelines.

## Maintain a mental model

Start with a clear idea of how you want the piece to sound.
Perhaps you already have this.
Try listening to multiple recordings -
not to copy them, but to get ideas.

You'll try to approximate your mental model using Numula.
This is an iterative process.
At any given point you'll have

1. The mental model
1. The current Numula output

The mental model may change over time;
the important thing is to maintain it.
Avoid the mode in which you lose track of the mental model
and just fiddle around with the Numula version.

## Structuring nuance specifications

### Using multiple layers

It's useful to factor nuance into separate pieces;
this makes it easier to adjust things.
It doesn't hurt to have lots of layers - they don't have to be active all the time.
The important thing is have a framework where each nuance has a logical place,
and where you don't combine conceptually different nuances into one specification
(e.g. combining 1-measure swells with an 8-measure crescendo).

For example, the [Appassionata example](wiki/Example%3A-Appassionata) uses
the following layers (each layers is a PFT, described using shorthand).

For volume:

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

For timing:

* A PFT that defines overall tempo,
usually at the time scale of 2+ measures.
* A PFT that defines fluctuations:
pauses (before and after beats)
and accel/rit at the 1 measure time scale.
These is where you would specify phrase endings.

For pedal:

* A shorthand PFT for the MIDI sustain pedal.
* For each hand, a PFT for virtual sustain pedal.

### Tag notes based on nuance

For piano pieces, you'll probably want to tag the LH and RH.
You can also tag particular themes or motifs,
or any other grouping that you want to target.
The shorthand notation provides a ```<tag ... tag)``` feature for this purpose.

## Efficiency

PFTs are inherently efficient.
When you apply a PFT (say, with ```tempo_adjust_pft()```),
Numula scans the score until it reaches the start time of the PFT;
then it traverses the score and the PFT in parallel.

Many of the non-PFT nuance functions do a traversal of the time-ordered notes in a score.
For example, ```pause_after()``` scans the score until it reaches the time of the pause,
then adjusts the start times of all the subsequent notes.
If the score has lots of notes and you use lots of nuance functions,
it's possible that performance could become an issue
(although modern computers are so fast that this is unlikely).



Another possible way to increase efficiency (not currently implemented)
would be to let you apply nuance
to separate sections of a score, then combine them.
