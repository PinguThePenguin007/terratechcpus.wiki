## Description
ALU mode is used to perform various operations on register/direct values and to perform conditional/unconditional jumps.

## Operations

```
ADD   a + b
SUB   a - b
LSH   a << b
RSH   a >> b
MUL   a * b
DIV   a / b
MOD   a % b

[WORK IN PROGRESS]
FLAGS flags a
NOT   ! a
AND   a & b
OR    a | b
XOR   a ^ b
```
## Performing operations

Calculate `<regA> <operation> <regB>` and store the result in `<regA>`.

```
ALU <regA> <op> <regB>

ALU a add b
ALU j + m
```

### Direct value

Use a small (0-31) direct value instead of `<regB>`.

```
ALU <regA> <op> value <value>
ALU <regA> <op> v <value>

ALU a - value 2
ALU j * v 0b11
```

### More on flags

Flags tell additional information about the last operation that's been performed.

```
"C" -- carry
"Z" -- equal to zero
"E" -- even number
"N" -- actual result is negative
```

the `FLAGS` operation outputs the flags in the following format: 
```
000000CZEN 
```

You can then perform an operation like `AND` or `RSH` to extract the specific flag(s) you need. 

## Jumps

Jumps to a different place in the ROM. No values are written in `<regA>` if a jump is being performed.

The J register usually defines the position to which the execution will jump.

```
JZ  -- Jump if the result of <regA> <operation> <regB> is 0
JNZ -- Jump if the result of <regA> <operation> <regB> is not 0
JMP -- Unconditional jump
```

```
ALU <regA> <op> <regB> <jump_op>

ALU a - b JZ
ALU x % y JNZ
ALU a - v 5 JZ
ALU JMP
```

### Direct JMP

JMP to a hard-coded point in ROM, instead of the J register. 

Only the unconditional JMP supports this mode of operation.

```
ALU JMP direct <value>

ALU JMP direct 14
```