## Description
DATA mode is used for loading and transfering values from/to registers, and manipulation of the stack structure.

## Value transfer
Transfer contents of regB to regA. 
If the `>` modifier is used, transfer contents of regA to regB instead.

```
DATA <regA> <regB>
DATA <regA> < <regB>
DATA <regA> > <regB>

DATA a b
DATA a < b
DATA b > a
```

## Immediate value load
Load a value into a register.

```
DATA <reg> value <value>
DATA <reg> = <value>

DATA a value 2
DATA b = 0b10
```

## Stack manipulation
A [stack](https://simple.wikipedia.org/wiki/Stack_(data_structure)) is a special structure located in the RAM of the unit, with the stack pointer being the S register.

### Push
Push the contents of a register onto a stack.

```
DATA <reg> push stack

DATA x push stack
```

### Push value
Push a value onto a stack.

```
DATA push stack value <value>
DATA push stack = <value>

DATA push stack value 0b100
DATA push stack = 0xf0
```

### Pop
Pop a value from the stack and load it onto a register. 

```
DATA <reg> pop stack

DATA j pop stack
```