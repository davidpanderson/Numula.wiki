Much of the work in crafting a nuance specification
involves fiddling with parameters:
tempi, volume levels, pause durations, etc.

For example, you might have a volume PFT like

```python
vol('p 1/2 f 1/2 p')
```
in which the parameters are

* volume levels `p` and `f`,
which are shorthand for floating-point numbers, namely .67 and 1.33.
* `1/2`, specifying the durations of the cresc. and dim.

The process of adjusting a parameter, and hearing the result,
involves the following cycle:

* Bring the source code window to the front.
* Delete the old value.
* Enter the new value.
* Press Ctrl-s to save the file.
* Press Fn-F5 to run the program.
* Click on the Pianoteq timeline to go to
the desired starting point.

This cycle is cumbersome;
it involves numerous keystrokes, mouse movements, and mouse clicks.

To streamline this process, Numula offers a system called
Interactive Parameter Adjustment (IPA)
that shortens the cycle to:

* Press the up or down arrow keys to change the parameter value.
* Press Space to hear the relevant segment of the piece,
with the new parameters.

Ideally, Numula would have a GUI that's integrated
with a score editor like MuseScore,
and you'd be able to edit nuance using things like sliders.
IPA is a keyboard-only alternative.

## IPA-enabling a Numula program

To use a Numula program with IPA, you'll need make some minor changes.
First, import the IPA module:
```python
from numula.ipa import *
```

Decide what variables you want to adjust.
To declare an adjustable variable:
```python
var('v1', IPA_VOL, .2)
)
```
This declares a variable `v1` that represents a volume
multiplier, typically in the range 0 ... 2.
The name must be legal Python;
i.e. it must include only alpha, numeric, and _ characters,
and it must start with an alpha.

IPA supports several variable types:


| IPA type | data type | purpose | default step size | range |
| --- | --- | --- | --- | --- |
| IPA_VOL | float | volume level | .02 | 0..1 |
| IPA_VOL_MULT | float | volume multiplier | .04 | 0..2 |
| IPA_TEMPO | float | tempo (or multiplier) | 2 | 10..200 |
| IPA_DT_SCORE | string | score time interval | - | - |
| IPA_DT_SEC | float | real time interval | .01 | -1..1 |
| IPA_BOOL | boolean | e.g. turn a voice on/off | - |
| IPA_LAYER | layer control:<br>on: enable layer, show vars<br>off: disable layer, hide vars<br>hide: enable layer, hide vars| - | - |

The program must define a function `main()`
that returns a Nebula `Score` object.

The program should do other things - such as playing the score -
only if invoked as a script:
```python
if __name__ == '__main__':
    # here we're running as a script
```

Here's a complete example (examples/ipa_test.py).
It plays 8 notes with a crescendo/diminuendo.
The start, middle and end volumes (v1, v2, v3) are adjustable,
as are the durations of the crescendo (i1) and the diminuendo (i2).

```python
from numula.ipa import *
from numula.notate_score import *
from numula.notate_nuance import *

var('pvol', IPA_BOOL, True)
var('v1', IPA_VOL, .2, ['pvol'])
var('v2', IPA_VOL, .6, ['pvol'])
var('v3', IPA_VOL, .2)
var('i1', IPA_DT_SCORE, '1/2')
var('i2', IPA_DT_SCORE, '1/2')

if __name__ == '__main__':
    read_vars('test_ipa')

from numula.ipa import *

def main():
    ns = sh_score('1/32 *4 c5 d e f g a b c * 1/4 -c')
    ns.vol_adjust_pft(
        sh_vol(f'{v1} {i1} {v2} {i2} {v3}'),
        mode=VOL_SET
    )
    return ns

if __name__ == '__main__':
    import numula.pianoteq
    ns = main()
    fname = 'data/test_ipa.midi'
    ns.write_midi(fname)
    numula.pianoteq.play(fname)
```

In this example, `v1` and `v2` are "tagged"
with the boolean variable `pvol`.
If `pvol` is false, `v1` and `v2` are hidden
in the DIPA interface.

You can run this program directly:
```python
python test_ipa.py
```

If you've edited the parameters and saved the values
(see below) it will use the saved values.

## Adjusting parameters

The program `dipa.py` lets you vary parameters
in an IPA-enabled program - and hear the result -
with a streamlined interface as described above.
To use it with the above example:

```python
python numula/dipa.py test_ipa
```

Note: on Windows, `dipa.py` doesn't work in IDLE,
because of how IDLE handles keyboard input.
Instead, you must run it from either cmd or PowerShell.
(Tip: if you shift-right-click on a folder,
you'll get a menu item to open PowerShell in that folder.)

When it starts,
DIPA shows you a list of the program's adjustable variables
and their values.
The list is numbered,
and in the following commands variables are identified
by their number (not their name).

At any point one of the numeric variables is the 'current variable';
initially it's the first one.

Also, at any point there is a playback start time and duration,
in units of score time.
Initially start time is 0 and duration is 1 (i.e. 4 beats).

You can issue the following command lines (followed by Enter):

```
:p start dur
    Set the playback start time and duration, expressed as 1/4 or 0.25.

:<i>
    Select variable i as the current variable for adjustment
    with arrow keys (must be a numeric variable).

:<i> value
    Set the value of the specified variable.
    For boolean variables, 'value' is t or f.
    For Layer variables, 'value' is on, off, or hide

:s
    Show variable values, start time, and duration.

:w
    Write variable values to a file named e.g. `data/ipa_test.vars`.
    If this file exists when you run your program under IPA,
    variable values will be read from it.
    This lets you save your work.

:h or :help or :?
    Show list of commands

:q
    Exit DIPA
```

You can issue the following single-character commands:
```
up arrow / down arrow
    Increment or decrement the current variable by its step size.

<space>
    Render the score using current variable values,
    and play it with the current start time and duration.
```

## Using IPA with long, complex pieces

A piece may have many sections and many nuance layers,
potentially leading to hundreds of nuance parameters.
It's easiest to focus on a few (maybe 10 to 20) parameters at a time.

A strategy for doing this:

* Name the nuance layers.
For example, `ltt` could refer to the long-term tempo layer.
* Name the sections.
For example `8x11` could mean measures 8 through 11.
* Name adjustable variables in a systematic way:
for example `L_S_n` where `L` is the layer name,
`S` is the section name,
and `n` (1,2,...) identifies the particular variable.

When you're working on a particular layer/section combination,
you might want to have DIPA show only the relevant variables.
You can do this as follows:

Create boolean variables for section and layer, e.g.

```python
var('ltt', IPA_BOOL, True)      # show long-term tempo variables
var('m8x11', IPA_BOOL, True)    # show variables for m. 8-11
```

Then use these as 'tags' for nuance variables:

```python
var('ltt_m8x11_1', IPA_TEMPO, 60, ['ltt', 'm8x11'])
```

DIPA will show a variable only if all the tags are `True`.
So in this case you'll see the variable
only if both `ltt` and `m8x11` are True.

In addition, you may want to disable layers,
e.g. so that you can concentrate on one layer in isolation.
You can do this by using Boolean variables, e.g.
```python
var('enable_ltt', IPA_BOOL, True)
...
if enable_ltt:
    ns.tempo_adjust_pft(tempo('40 4/4 60'))
```

If you like, you can use a single IPA_LAYER variable
to both disable a layer and to hide its variables.
Or you can use 2 IPA_BOOLEAN variables to control these separately.

When you're done with a section,
you can take the final parameter values
(from the .vars file) and hardwire them into your program.
But you may as well leave them as adjustable variables,
so that you can come back to them in the future.
