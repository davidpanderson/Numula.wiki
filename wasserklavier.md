"wasserklavier" is a piano piece by Luciano Berio.
Here's [the score](http://continuum-hypothesis.com/berio_six_encores-pages-6-7.pdf).

Here's [a Numula program that renders it](https://raw.githubusercontent.com/davidpanderson/music/main/wasserklavier.py).

The rendition [without nuance](http://continuum-hypothesis.com/numula/wasserklavier_plain.mp3)

The rendition [with nuance](http://continuum-hypothesis.com/numula/wasserklavier.mp3)

Notes on the program:

* The score has 6 lines, so for clarity I divided things into functions accordingly.
I tagged notes with "line1", "line2" etc. so that could select them in nuance predicate functions.

* The music divides pretty cleanly into left and right hands parts,
each of which is mostly sequential (i.e. has no overlapping notes).
I tagged some of the RH notes with "rh", using the "(rh" notation,
so that I could roll RH and LH notes separately.

* I emphasize top notes (those tagged "highest") fairly strongly: 1.2.
My synthesizer (Pianoteq) seems to play lower notes louder.

* For the octave grace notes (lines 3/4/5) I back up the time by 1/32,
and play them as 64ths.

* I added a normally-distributed time offset with stddev .02 sec
to give it a human feel.