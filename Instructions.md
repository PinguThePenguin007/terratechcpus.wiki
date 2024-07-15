## What are they
Instructions are the direct way of writing programs for the CPU.
They are interpreted by the assembler and are turned into raw binary data before (usually) being converted to the game-friendly format (decimal values from 0 to 999 to put into an input block).

For example:
```
ALU a - b jz
```
is converted to:
```
0100000101
0001000000
```
and then converted for you to put into input blocks:
```
261-064
```
where the first value goes into the upper block.

You can try converting that instruction [manually](https://github.com/PinguThePenguin007/terraltair/blob/main/TerrAltair%20instruction%20layout.txt) to better understand what the assembler is doing.

## Syntax
Instructions must always start with a MODE that the CPU is going to be in. Then must follow the control words that correspond to the MODE. Those are better described in the [following] sections of the wiki.


The order of those words often does not matter, BUT: 

The first control word that is a register corresponds to location A in the resulting instruction. The second one corresponds to location B.

Example:
```
DATA b < m
```
will correspond to: 
```
0000101000
0000000000
```
as b has the ID of 001, and M has the ID of 010.

All control words must be separated by spaces to be interpreted correctly. However, whether a word is lower- or upper-case doesn't matter. 