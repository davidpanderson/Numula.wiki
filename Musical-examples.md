The audio in these examples
was generated using [Pianoteq](https://www.modartt.com).
In the versions without nuance, all notes have MIDI velocity 64.

| Composer | Work | Year | With nuance | Without nuance | Source code | Comments |
| --- | --- | --- | --- | --- | --- | --- |
| Luciano Berio | wasserklavier | 1965 | [listen](https://continuum-hypothesis.com/numula/wasserklavier9.mp3) | [listen](https://continuum-hypothesis.com/numula/wasserklavier_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/wasserklavier.py) | [view](https://github.com/davidpanderson/Numula/wiki/Musical-examples#wasserklavier) |
| Robert Helps | Homage a Faure | 1972 | [listen](https://continuum-hypothesis.com/numula/helps_faure.mp3) | [listen](https://continuum-hypothesis.com/numula/helps_faure_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/helps_faure.py) | |
| Robert Helps | Homage a Rachmaninoff | 1972 | [listen](https://continuum-hypothesis.com/numula/helps_rach.mp3) | [listen](https://continuum-hypothesis.com/numula/helps_rach_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/helps_rach.py) | |
| Robert Helps | Homage a Ravel | 1972 | [listen](https://continuum-hypothesis.com/numula/helps_ravel.mp3)| [listen](https://continuum-hypothesis.com/numula/helps_ravel_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/helps_ravel.py) | |
| Beethoven| Sonata Opus 57, 3rd mvt.| 1804-1805 | [listen](https://continuum-hypothesis.com/numula/op57.mp3) | [listen](https://continuum-hypothesis.com/numula/op57_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/op57.py) | [view](wiki/Example:-Appassionata)|
| Chopin | Prelude no. 5| 1838-1839 | [listen](https://continuum-hypothesis.com/numula/chopin_prelude.mp3) | [listen](https://continuum-hypothesis.com/numula/chopin_prelude_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/chopin_preludenpy) | |
| Chopin | Nocturne op. 9 no. 1 (excerpt)| 1831-1832 | [listen](https://continuum-hypothesis.com/numula/nocturne.mp3) | [listen](https://continuum-hypothesis.com/numula/nocturne_plain.mp3) | [view](https://github.com/davidpanderson/Numula/blob/main/examples/nocturne.py) | |

# Wasserklavier

"wasserklavier" from Six Encores by Luciano Berio.

* [The score](http://continuum-hypothesis.com/numula/berio_six_encores-pages-6-7.pdf).
* Numula renditions [with nuance](http://continuum-hypothesis.com/numula/wasserklavier.mp3) and [without nuance](http://continuum-hypothesis.com/numula/wasserklavier_plain.mp3)

A couple of human performances:

* [By me](http://continuum-hypothesis.com/piano/berio_wasser.mp3)
* [By Hélène Grimaud](https://www.youtube.com/watch?v=rm7K-8eai1Y)

Notes:

* The score has 6 lines, so for clarity I divided things into functions accordingly.
I tagged notes with "line1", "line2" etc. so that I could select them in nuance selector functions.
* The music divides pretty cleanly into left and right hands parts,
each of which is mostly sequential (i.e. has no overlapping notes).
I tagged the RH notes with "rh"
so that I could roll RH and LH notes separately.
* I emphasize top notes (those tagged "top") fairly strongly: 1.2.
The synthesizer I'm using (Pianoteq) seems to play lower notes louder.
* I tagged a few notes with "more" and "less",
and adjusted their volume accordingly.
* I added a normally-distributed time offset with stddev .015 sec
to give it a human feel.
This makes a surprisingly big difference.
* I didn't use pedal, either sustain or soft, but I probably should.
