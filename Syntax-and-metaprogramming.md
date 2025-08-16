Now let's move on to the main things.

## Static types
To denote values that are known at compile time, there is the 'static' keyword:
```lua
variable: static integer = 0
```

This keyword means that **the value is known at compile time, but does not mean that it is a constant.** It can be changed if the value is also known at compile time. Also this type can be cast to a type without 'static', but not back.
```lua
variable = variable + 1 -- Value will be 1
```

To work with it, there is the each construct, as well as 'static if'.

The each construct allows you to make a foreach loop over a static array, in which case the body of each will be inserted into an equal number of elements in the array, where the value will be replaced by an element of the appropriate index.
```lua
characters: static character* = "Hello, world"
each char, characters {
    putchar(char)
}
```
After inserting
```lua
characters: static character* = "Hello, world"
putchar('H')
putchar('e')
putchar('l')
...
```

In the case of 'static if', it asks for a static value of the integer type in the expression; if the value is true, it will insert the body; if it is not equal to one, it will insert the body (if with it) of the 'else' block.
```lua
characters: static character* = "Hello, world"
each char, characters {
    static if char != 'l' {
        continue
    }

    putchar(char)
}
```
After inserting
```lua
characters: static character* = "Hello, world"
putchar('l')
putchar('l')
putchar('l')
...
```

## Macroses
The language allows you to create complex macros. You can insert the necessary pairs of words, arguments (with type expansion), as well as special settings into macros, while being convenient, concise and simple.

```lua
syntax add [left: integer] [right: integer] end {
    left + right
}

print(add 2 2)
```

Macros, like variables, functions and typedata, can only be declared inside a function, which allows you to do interesting things with the help of a special 'before' setting.
