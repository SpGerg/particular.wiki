## Include

To add headers from the C language, there is the keyword 'include', followed by the name.
```
include stdlib
```

The language parser will get the source code of the file, pass it through the preprocessor, using the environment macros, and the transferred ones, after that it will find the declarations of functions and types, and add them. Built-in functions do not work on such functions and types: 'ptcl_get_statements'.
```lua
include stdlib

function main(): integer {
    printf("Hello, world!")
    return 0
}
```