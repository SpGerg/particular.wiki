Now let's move on to the main things.

## Static types
To denote values that are known at compile time, there is the 'static' keyword:
```lua
variable: static integer = 0
```

This keyword means that **the value is known at compile time, but does not mean that it is a constant.** It can be changed if the value is also known at compile time.
```lua
variable = variable + 1 -- Value will be 1
```

To work with it, there is the each construct, as well as 'static if':


