"wasserklavier" is a piano piece by Luciano Berio.

* [The score](http://continuum-hypothesis.com/numula/berio_six_encores-pages-6-7.pdf).
* [A Numula program that renders it](https://raw.githubusercontent.com/davidpanderson/music/main/examples/wasserklavier.py).
* The rendition [with nuance](http://continuum-hypothesis.com/numula/wasserklavier.mp3)
* The rendition [without nuance](http://continuum-hypothesis.com/numula/wasserklavier_plain.mp3)

For reference, a couple of human performances:

* [By me](http://continuum-hypothesis.com/piano/berio_wasser.mp3)
* [By Hélène Grimaud](https://www.youtube.com/watch?v=rm7K-8eai1Y)

Program notes:

* The score has 6 lines, so for clarity I divided things into functions accordingly.
I tagged notes with "line1", "line2" etc. so that I could select them in nuance predicate functions.
* The music divides pretty cleanly into left and right hands parts,
each of which is mostly sequential (i.e. has no overlapping notes).
I tagged the RH notes with "rh", using the "(rh" notation,
so that I could roll RH and LH notes separately.
* I emphasize top notes (those tagged "top") fairly strongly: 1.2.
The synthesizer I'm using (Pianoteq) seems to play lower notes louder.
* I tagged a few notes with "more" and "less",
and changed their volume accordingly.
* I added a normally-distributed time offset with stddev .015 sec
to give it a human feel.
This makes a surprisingly big difference.
* I didn't use pedal, either sustain or soft, but I probably should.