Numula includes some basic functions for manipulating audio signals.
Software synthesizers (such as Pianoteq) let you render MIDI files to .wav files.
This module lets you read .wav files into memory,
combine and change them, and write them to .wav files.
In memory, audio signals are represented as lists of floating-point sample pairs.

    from numula_audio import *
    show_info(fname)

prints the parameters (frame rate, sample size, etc.) of the given .wav file.

    graph(fname, nframes)

draws a graph of the first N frames of the given .wav file
(a 'frame' is a stereo pair of samples).

    samples = read_wav(fname)

reads the given .wav file into memory.

    write_wav(fname, samples)

writes the samples to the given file.

    zero_signal(nframes)

Returns a zero signal with the given number of frames.

    scale(samples, gain)

multiples the samples by the given value.

    pan_signal(isig, framerate, ang, pos, osig)

Add the input signal "isig" to the output signal "osig",
panning it according to the function pos(),
which maps time (in seconds) to stereo position (-1..1).
"ang" is the separation (0..1) between the input channels;
if 0, the channels are summed (i.e. treated as mono).

## Specifying stereo position in score time

The ```pos``` argument to ```pan_signal()``` is in terms of
seconds, i.e. performance time.
What if you want to specify position as a function of score time,
e.g. that a voice should pan from left to right over 4 measures?
