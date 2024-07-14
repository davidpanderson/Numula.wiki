A Numula nuance specification is divided into layers:
for example, for volume control you might have one layer
for long-term change
and others for beat- or measure-level changes.

A layer might look something like:

```python
vol('p 1/2 f 1/2 p')
```
which specifies a 2-beat crescendo followed
by a 2-beat diminuendo.
The ```1/2``` specifies timing (the durations of the cresc. and dim.).
The ```p``` and ```f``` (which are shorthand for floating-point numbers,
namely .67 and 1.33).
These are the 'parameters' of the specification.
Depending on the type of the layer,
parameters can be tempi, volume levels, pause durations, etc.

Much of the work in crafting a nuance specification
involves fiddling with parameters.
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

To accelerate editing, Numula offers a system called
Interactive Parameter Adjustment (IPA)
that shortens the cycle to:

* Press the up or down arrow key to change the parameter value
(or for non-numeric parameters, enter a new value).
* Press Space to hear the relevant segment of the piece,
with the current parameters.

Ideally, Numula should have a GUI that's integrated
with a score editor like MuseScore,
and you should be able to edit nuance using things like sliders.
IPA is a stop-gap measure until such a GUI is developed.

## IPA-enabling a Numula program

Suppose you have a Numula program.
To use it with IPA, you'll need make some minor changes.
First, import the IPA module:
```python
import ipa
```

Decide what variables you want to adjust.
To declare an adjustable variable:
```python
ipa.var(
    name,               # variable name
    value,              # initial value
    increment,          # amount to increment or decrement by
    min,                # min value
    max,                # max value
    adjustable = True,  # whether variable can be adjusted
    numeric = True,     # whether the parameters is numeric
    desc = None         # (string) description of the variable
)
```

The program can then refer to the variable as

```python
ipa.name
```

There are handier ways to declare specific types of variables:

```python
ipa.vvar(name, value)
ipa.tvar(name, value)
ipa.ivar(name, value)
```

```vvar()``` is for volume levels.  The range is 0..2 and the step is 2.

```tvar()``` is for tempi.  The range is 10..200 and the step is 3.

```ivar()``` is for time intervals (or any textual variable).

The program must define a function ```main()```
that returns a Nebula ```Score``` object.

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
import ipa
from numula.notate_score import *
from numula.notate_nuance import *

def main():
    ipa.vvar('v1', .2)
    ipa.vvar('v2', .6)
    ipa.vvar('v3', .2)
    ipa.ivar('i1', '1/2')
    ipa.ivar('i2', '1/2')
    ns = n('1/8 c5 d e f g a b c 1/2 -c')
    ns.vol_adjust_pft(
        vol(f'{ipa.v1} {ipa.i1} {ipa.v2} {ipa.i2} {ipa.v3}'),
        mode=VOL_SET
    )
    return ns

if __name__ == '__main__':
    import numula.pianoteq
    ns = main()
    fname = 'data/nsh_test.midi'
    ns.write_midi(fname)
    numula.pianoteq.play(fname)
```

You can run this program directly:
```python
python test_ipa.py
```

## Adjusting parameters

The program ```dipa.py``` lets you vary parameters
in an IPA-enabled program - and hear the result -
with the streamlined interface described above.
To use it with the above example:

```python
python dipa.py ipa_test
```

This shows you a list of your program's adjustable variables
and their values.
At any point one of these is the 'current variable';
initially it's the first one.

Also, at any point there is a playback start time and duration,
in units of score time.
Initially start time is 0 and duration is 1 (i.e. 4 beats).

You can now issue the following commands:

```
:t start dur
```
Set the playback start time and duration.

```
:v name
```
Set the current variable (must be a numeric variable).

```
:v name value
```
Set the value of the given non-numeric variable

```
up arrow / down arrow
```
Increment or decrement the current variable
by the amount specified in its declaration.

```
<space>
```
Recompute the score using current variable values,
and play it with the current start time and duration.

```
:s
```
Show variable values and start time / duration.

```
:w
```
Write variable values to a file, e.g. ```ipa_test.vars```.
If this file exists when you run your program under IPA,
variable values will be read from it.
This lets you save your work.

## Working with IPA

In general it's easier to work on one short segment at a time.
Here's a strategy for developing nuance for a long piece.

* Give names to the different nuance layers.
For example, ```ltt``` could refer to the long-term tempo layer.
* Give names to the different sections of the piece.
For example ```8to11``` could mean measures 8 through 11.
* Name adjustable variables in a systematic way:
for example ```L_S_n``` where ```L``` is the layer name,
```S``` is the section name,
and ```n``` (1,2,...) identifies the particular variable.
* Define variables that enable editing of particular layers and sections,
for example ```edit_ltt``` and ```edit_8to11```.
Use these in variable declarations, e.g.
```python
edit_ltt = True
edit_8to11 = True
ipa.var('ltt_8to11_1', .2, .05, can_edit=edit_ltt|edit_8to11)
```

Enable editing for (say) the first section.
Use IPA to find values you like for its adjustable variables.
Remember to save these using ```:w```.

In the course of this you might add new adjustable variables,
perhaps shuffling variable names so that
a name refers to a different parameter.
Before doing this, copy variable values
from the ```.vars``` file into your program source code.
