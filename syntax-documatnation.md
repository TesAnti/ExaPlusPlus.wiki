# Syntax documentation

## literals

Exa++ has number, variable(the only variable you can use is **`x`**) and environment variable(you can meet them in some levels, their names starting with `#`)
```cpp
x = 1;
x = #env;
```


## increment/decrement
```
x++;
x--;
```
compiles to
```
ADDI X 1 X
SUBI X 1 X
```
## movement
Exa++|Compiled to| Description
-----|------|------
```link R/N;```|```LINK R/N```|Traverse the link with the specified ID

## networking
Exa++|Compiled to|Description
-----|------|------
```mode;```|```MODE```|Toggle between global and local mode
```send R/N;```|```COPY R/N M```| Sends R/N to other exa in respect to selected mode
```x = recv;```|```COPY M X```| Receives from other exa in respect to selected mode

## files
Exa++|Compiled to| Description
-----|------|------
```make;```|```MAKE```| Create and grab a new file
```drop;```|```DROP```| Drop file
```grab R/N;```|```GRAB R/N```| Grab the file with the specified ID
```seek R/N;```|```SEEK R/N```| Move the file cursor forward (positive) or backward (negative) by the specified number
of values.
```x = read;```|```COPY F X```| Reads selected value from file
```write R/N;```|```COPY R/N F```| Writes R/N into the file
```cut;```|```VOID F```| Cuts out(removes) currently selected value from file
```x = eof;```|```COPY EOF X```| Checks if there is an end of file

## other

Exa++|Compiled to| Description
-----|------|------
```kill;```|```KILL```|Terminate another EXA in the same host as this EXA
```die;```|```HALT```|Terminate this EXA
```wait;```|```VOID M```|Waits until received massage from other exa

special case for `SWIZ`. it is expression now instead of statement.

```x=x|1234```

will compile to:

```SWIZ X 1234 X```

## math
Mathematical expressions can be written as in any other programming language.
```
x = 2 + 3 * 4;
```
will be compiled to
```
MULI 3 4 T
ADDI 2 T T
COPY T X
```
in respect to correct operations order(multiplication done first)

**WARNING!** you can't popperly compute expressions like `x = (2 + 3) * (2 + 2)` since it would require a stack whish we don't have in EXAPUNKS.
Expressions like `x = (2 + 3) * 4 * 4` will wokr just fine. So simpple rule is to use only one parenthesis pair.


## control flow
Exa++ has `if` statement similar to C++. `else` part is optional.
```
if (x > 0)
{
    grab 100;
}
else
{
    grab 200;
}
```
will be compiled to
```
; IF0
TEST X > 0
FJMP IF0_ELSE
GRAB 100
JUMP IF0_END
MARK IF0_ELSE
GRAB 200
MARK IF0_END
HALT
```

## loops
### forever
used when you need constantly repeat the same action:
```
forever{
    grab 400;
    drop;
}
```
compiles to
```
; FOREVER0
MARK FOREVER0_START
GRAB 400
DROP
JUMP FOREVER0_START
MARK FOREVER0_END
HALT
```
### while
```
while(x<10){
    x++;
}
```
compiles to
```
; WHILE0
MARK WHILE0_START
TEST X < 10
FJMP WHILE0_END
ADDI X 1 X
JUMP WHILE0_START
MARK WHILE0_END
HALT
```

## exa definition
You can use exa definitions to spawn exas later. You can spawn an exa using `spawn` command
```
exa test{
  x=1;
}
spawn test;
```
compiles to:
```
REPL test
HALT
MARK test
COPY 1 X
HALT
```

