# Syntax documentation

## literals

You have number, variable(the only variable you can use is **`x`**) and environment variable(you can meet them in some levels, their names starting with `#`)
```cpp
x = 1;
x = #env;
```

## statements

Exa++|Compiled to
-----|------
`Grab 100;`|`GRAB 100`
`Link 100;`|`LINK 100`
`Drop;`|`DROP`
