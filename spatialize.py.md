The ```spatialize``` module has basic functions for manipulating audio signals.
The goal of these functions is to let you "spatialize" music; that is, to

* divide a piece into separate voices;
* have each voice seem to emanate from different point in space;
* move these points over time, algorithmically.

Currently only stereo position is supported:
voices can be located along a line between L and R speakers.
In the future we hope to support 3D binaural sound.

## Accessing WAV files

Software synthesizers (such as Pianoteq) let you render MIDI files to .wav files.
This module lets you read .wav files into memory,
combine and change them, and write the results to .wav files.
Audio signals are stored in memory as lists of floating-point sample pairs.
Each sample pair is called a 'frame'.

    from spatialize import *
    show_info(fname)

Print the parameters (frame rate, sample size, etc.) of the given .wav file.

    n = nframes(fname)

Return the number of frames in a WAV file.

    graph(fname, nframes)

Draw a graph of the first N frames of the given .wav file.

    samples = read_wav(fname)

Read the given .wav file into memory.

    write_wav(fname, samples)

Write the samples to the given file.

    zero_signal_ns(nsamples)

Return a zero signal with the given number of samples.

    zero_signal_t(nsecs, framerate)

Return a zero signal with the given duration.

    scale(samples, gain)

Multiply the samples by the given value.

    pan_signal(isig, framerate, ang, pos_array, osig)

Add the input signal ```isig``` to the output signal ```osig```,
spatializing it according to the per-sample list of stereo positions ```pos_array```.
Each value is from -1 (left) to +1 (right).
"ang" is the separation (0..1) between the left and right input channels;
if 0, the channels are summed (i.e. treated as mono).
Panning is done using the
[constant power](https://www.cs.cmu.edu/~music/icm-online/readings/panlaws/index.html) formula.

If isig and pos_array have different numbers of frames,
the shorter of the two is used.
osig must be at least as long as this.

## Specifying stereo position in score time

The ```pos_array``` argument to ```pan_signal()``` is in terms of
seconds, i.e. performance time.
But to be musically useful we need two things:

* To specify position as a function of score time, e.g. a voice should pan from left to right over 4 measures.
* To specify changing position as a [piecewise function of time](https://github.com/davidpanderson/Numula/wiki/Nuance.py#piecewise-functions-of-time),
the same as volume and tempo changes.

These capabilities are provided by the function

    NoteSet.get_pos_array(pos_pft, framerate)

This takes a PFT describing a stereo position trajectory (over score time).
It returns a per-frame list of stereo positions as required by pan_signal().
Call this after all timing adjustments have been done.

```get_pos_array()``` works by constructing a monotonic linear map from performance time to score time,
then looping over frames and evaluating the PFT at the corresponding score time.

## Example