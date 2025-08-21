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

### Built-in functions and typedata
The parser adds a set of built in functions and typedata:
* ptcl_statement_t - is a representation of statement ast
* ptcl_expression_t - is a representation of expression ast
* ptcl_token_t - is a representation of token
* ptcl_get_statements(static character*): static ptcl_statement_t* - returns statements of the function with the given name.
* ptcl_get_statements(static concrete(...)): static ptcl_statement_t* - returns statements of the function
* literally(...): static ptcl_token_t[] - receives tokens as input and returns an array of the created token structures
* insert(static ptcl_statement_t*) - inserts a set of statements
* insert(static ptcl_expression_t*) - inserts a set of expressions
* insert(static concrete(...)) - inserts a body of function
* insert(static ptcl_token_t*) - inserts a set of tokens

### 'literally' modificator
This modifier is applied to arguments of types 'ptcl_statement_t', 'ptcl_expression_t', 'ptcl_token_t', which specifies that when passing a value, it will accept the value as is. That is:

function foo(tokens: literally token*): void {
...
}

foo(some tokens 123)

With types 'ptcl_statement_t' and 'ptcl_expression_t' it works similarly.

## Macroses
The language allows you to create complex macros. You can insert the necessary pairs of words, arguments (with type expansion), as well as special settings into macros, while being convenient, concise and simple.

```lua
syntax add [left: integer] [right: integer] end {
     left + right
}

print(add 2 2)
```

For the sake of macros hygiene, it is possible to create anonymous variables, functions, etc. using the '~' sign.
```lua
syntax some_macros end {
    ~variable = 2 -- The variable name will not collide with others (if there is an anonymous variable with the same name in other syntax, there will be no problems).
    print(~variable)
}
```

Macroses, like variables, functions and typedata, can be declared inside a function, which allows you to do interesting things with the help of a special 'before' setting.

Let's imagine a situation: we are developing a library for where in the function block, there should be some macros only for it. In this case, it is very necessary.

```lua
syntax special [before {
    function ~block(): void {
        syntax very special end { ... }
    }] [body: void()] end {
        insert(body) -- insert body tokens
    } -- close the function above

    ~block()
}
```

In this example, we create unique syntaxes inside an anonymous function, so they will remain within its scope.
After 'before' comes the value, and after that there must be 'end' or 'after' with a block.

Note: when the parser parses the syntax usage and encounters 'before' on the way, when parsing the expression, it saves their positions, and when it is sure that the syntax is correct, it inserts the 'before' tokens and then parses the expression.

### Word type
In macros, you can specify the type 'word', then to pass the value you will simply need to write the word:
```luau
syntax let [name: word] end {
    !name:
}

let x = 2
```
With the help of the '!' sign, we understand that we want to substitute a word; if we need to substitute two words into one, we can use the construction:
```luau
<__internal_name !name> 
```

### Practical example of syntaxes
```luau
syntax list([T: word]] end {
    static if not defined(<list_!T>) {
        {
            global typedata <__list_!T>(...)
            global type <list_!T>: list { function at(index: integer): !T { ... }  }
        }
    }

    <list_!T>
}

list: list(integer) = ...

-----

list: { global typedata __list_integer(...) global type list_integer: list { ... } } list_integer = ...

-----

global typedata __list_integer(...) 
global type list_integer: list { ... }

list: list_integer = ...
```
