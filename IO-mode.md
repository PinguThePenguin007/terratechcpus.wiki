## Description
IO mode is used to interact with one of the 8 modules that may be attached to the unit.

## Identification
The 8 modules can be either identified with numbers of range 0-7 (any base may be used), or the color of their plug on the unit's IO interface:

```
   RED = 0
  BLUE = 1
 GREEN = 2
YELLOW = 3
ORANGE = 4
 BROWN = 5
  PINK = 6
PURPLE = 7
```

### Plug pinout

```
Red wire - data to be written into module
Blue wire - data to be read from module
Green wire - set to 1 if writing into module
Yellow wire - share CPU clock with module (if enabled)
```

## Read
Read a value from a module and write it into a register.

Can be omitted as it's the default state of this mode's operation.

```
IO read <reg> <addr>
IO <reg> < <addr>
IO <reg> <addr>

IO a < yellow
IO ram read red
```



### Ignore read value
Throw away the value that's being read, and don't write it into any registers.

```
IO throw <addr>
IO | <addr>

IO read b throw brown
IO x | green
IO | pink
```

## Write
Write one of the register's contents into a module.

```
IO write <reg> <addr>
IO <reg> > <addr>

IO write a orange
IO s > purple
```

### Direct write
Directly write a value of range 0-255 into a module.

```
IO write direct <addr> <value>
IO > <addr> = <value>

IO write direct yellow 42
IO > red = 0xff 
```

## Pulse clock
Pulse the module's clock.
May be used with any operation of this mode.

```
IO read <reg> <addr> clock
IO write <reg> <addr> clock
IO write <reg> <addr> *
IO read throw <reg> <addr> clock

IO j pink *
IO y > green *
IO blue | *
```

