## What are labels
Labels are special variables that can be assigned and then used with instructions for more flexibility. 

Label names shouldn't have spaces or other special characters in them. They're also case-insensitive.

You can assign a label using the following convention:

```
:your_label = 10

:youcanalsodofunkynumbers = 0x0h

:andcontrolwords = write
:or = JZ
:andeven = ram
```

And then use it in an instruction like so:

```
data a value $your_label

alu $andeven $or add value 0

IO $andcontrolwords 2 direct $youcanalsodoFuNkYnumbers -- case insensitive btw!
```
Adding a comment to a line that has a label assignment will result in an error. (sorry)

## Positional labels

Positional labels get assigned the position of the instruction after them in the program:

```
DATA a value 0x0F -- line count starts from 0 :)
DATA j value $pos_label
:pos_label -- will get assigned a value of 2
ALU m add value 1
data ram a 
ALU m JNZ sub value 8

```

Extremely useful for usage with the JUMP instructions.