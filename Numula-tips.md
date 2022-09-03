
## Structuring nuance specifications

If you try to make a rendition that approximates a human performance
(or has a similar level of complexity)
you'll find that it takes a lot of thought, work, and time.
Here are some general guidelines:

* Use multiple layers: for example, one PFT to vary volume
at the phrase/section level (~8 measures)
and another PFT for the beat/measure level.
Similarly for timing.
Numula's primitives are multiplicative for the most part,
so they layer easily.

* For pieces with a lot of structure,
you want to be able to use programming constructs
(loops, functions, etc.) to compactly express nuance.
One way to do this is to use Python code to build PFTs
(append segments to a list).

* Tag notes in a way that facilitates nuance specification.
For piano pieces, you'll probably want to tag the LH and RH.
You can also tag particular themes or motifs,
or any other grouping that you want to target.
The textual notation provides a ```<tag ... tag)``` feature for this purpose.

## Efficiency

The nuance functions all do a traversal of the time-ordered notes in a score.
For example, ```pause_after()``` scans the score until it reaches the time of the pause,
then adjusts the start times of all the subsequent notes.
If the score has lots of notes and you use lots of nuance functions,
it's possible that performance could become an issue
(although modern computers are so fast that this is unlikely).

PFTs are inherently efficient.
When you apply a PFT (say, with ```tempo_adjust_pft()```),
Numula scans the score until it reaches the start time of the PFT;
then it traverses the score and the PFT in parallel,
and stops when the end of one of them is reached.

Another possible way to increase efficiency (not currently implemented)
would be to let you apply nuance
to separate sections of a score, then combine them.