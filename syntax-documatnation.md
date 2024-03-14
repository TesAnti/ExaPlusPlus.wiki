# Syntax documentation

## literals

You have number, variable(the only variable you can use is **`x`**) and environment variable(you can meet them in some levels, their names starting with `#`)
```cpp
x = 1;
x = #env;
```

## statements

### movement
Exa++|Compiled to| Description
-----|------|------
```link R/N;```|```LINK R/N```|Traverse the link with the specified ID

### networking
Exa++|Compiled to|Description
-----|------|------
```mode;```|```MODE```|Toggle between global and local mode
```send R/N;```|```COPY R/N M```| Sends R/N to other exa in respect to selected mode
```x = recv;```|```COPY M X```| Receives from other exa in respect to selected mode

### files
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

### other

Exa++|Compiled to| Description
-----|------|------
```swiz x 1234```|```SWIZ X 1234 X```|Swizzle the value of the first operand using the value of the second operand as a swizzle
mask and store the result in the third operand
```kill;```|```KILL```|Terminate another EXA in the same host as this EXA
```die;```|```HALT```|Terminate this EXA
```wait;```|```VOID M```|Waits until received massage from other exa

### math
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

### control flow


