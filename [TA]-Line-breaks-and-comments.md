## Line breaks

You can break an instruction using the `;` symbol:

```
ALU m;
sub value 1

DATA push;
stack;
value 2
```

Breaks are allowed anywhere in the instruction as long as they don't split words in two.

## Comments

You can make a comment by placing `--` at the start of it:

```
-- just a comment, nothing special

IO ram write clock 7 -- wow, a comment at the end of an instruction!
```