## Language syntax
In general, the syntax of the language is similar to TypeScript, but with strict static typing and direct memory management.

### Variables
Unlike the C programming language, variables in Particular can be declared only once (but mutable). There are two declaration options:
```lua
variable: integer = 2
```
or
```lua
variable := 2
```
In the second variant, the variable type is taken from the value. 
**A variable declaration requires a value**, this is created to avoid undefined behavior as in C.

In the Particular programming language, it adds all the basic types from the C language, but some with different names:
* pointer - void*,
* (...): <return_type> - <return_type> (*?)(...)
* character - char,
* long - long,
* double - double,
* float - float,
* integer - int,
* void - void.

Creating a pointer type is the same as in C.
const works the same way as in C.

We can add the const modifier to a variable declaration, which will mean the same as const <type>
```luau
const value := ...
```

### Functions
Creating functions is the same as in TypeScript:
```ts
function foo(name: character*): void {
    ...
}
```

### Typedatas
There is a syntax for declaring structures:
```ts
typedata bar(name: character*, anonymous_unions_not_allowed: union(...))
```

When adding typedata, the translator creates an alias for them: typedef struct [name] {...} [name];

Same work with unions, but with different keyword:
```luau
union bar(...)
```

### Types
Types in the language are nothing more than compilation constraints, they wrap around data or the same types:
```luau
type string: character* {
    -- Self as first argument is required
    function length(self: const const) { -- constant argument and constant the value of pointer, we can skip the type name
        return strlen(self) -- self its character*
    }
}

syntax s[content: character[]] {
    (string) content -- cast
}

value: string = #s"Hello, world!"
```

We can write "up" before it to indicate that the parent's data (or the data itself) is needed to create this type, but we can be cast to the parent:
```luau
type safe_string: up string { ... }

value: safe_string = safe"Hello, world!"
just: string = value
```

When creating a type, we can specify multiple types that can be cast to each other from left to right:
```luau
type array_string: up safe_string, up character[] { ... }

value: array_string = "Hello, world!"
just: string = value
```

If we want to create a type that can be cast to its parent and back, we can write 'optional' before the type, this is somewhat similar to aliases in C.
```luau
optional type percent: float { ... }
value: percent = 2
float_value: float = value
```

**Also, if an object of a type is marked with the const modifier, then we can call functions whose self is also marked with the same one.**

### 'global' modificator
The programming language supports nested functions, typedata and types. In the code translated into C, their name will be changed and there will be an imitation of nesting:
```luau
function main(): integer {
    variable := 0

    function inner(): void {
        variable += 1
    }

    inner()
}
```
translated
```cpp
void __main_inner(int *variable) {
    *variable = *variable + 1;
}

int main() {
    int variable = 0;
    __main_inner(&variable);
}
```

Other nested entities operate in approximately the same way.

_Note: **The language doesn't support closures! Only nesting**!_

In case of using the 'global' modifier, entities will be inserted into the global scope from the parser side, and from the declaration side they will be moved to the beginning of the file, before the user code. 

```luau
function foo(): void {
    global typedata bar(...)
}

function other(): void {
    instance := bar(...)
}
```
translated:
```cpp
typedef struct bar { ... } bar;

void foo() {}

void other() {
    bar instance = { ... }
}
```

Global functions in types:
```luau
type string: character* {
    global function create(value: character*): string {
        return (string) value
    }
}

value := string::create("Hello, world")
```

### None and null
Null in the language is equivalent to the 'NULL' macro from stdlib.h. And 'none' represents the default value. In the case of typedata, these are the default member values:
```luau
foo: integer = none -- 0
bar: pointer = none - null -> NULL

typedata example(name: character*, value: integer)
structure: example = none -- { name = null, value = 0 }
print(structure.name == none and structure.value == none) -- true
```

**_Note: 'none' cannot be used when checking structures. If this were possible, then it would be necessary to define mechanisms for comparing structures, for this reason there is no such function at the moment._**

### Attributes
Using attributes, we can specify what to do or give instructions to the compiler.
```luau
@[example]
function bar(): void {}

@[special]
variable := 2
```

Special attributes:
* **typedef** - tells the translator to generate a typedef and use the new type name instead of the wrapped type.
    ```luau
        optional type foo: void()
        @[typedef]
        optional type bar: void()
    ```

    in C:
    ```c
        // 'foo' will be inserted into the used code as is
        typedef void (*bar)(void)
    ```
* **guaranteed_inlinable** - ensures aggressive function insertion without translation

### Auto
Due to strong typing, quickly casting the same pointers to pointers of different types requires casting, and due to their syntax, the code can become longer. The 'auto' keyword provides a solution. It allows you to specify a cast to the expected type.
```luau
instance: foo* = malloc(sizeof(foo)) -- Error: Cannot directly cast pointer to foo*
instance: foo* = (foo*) malloc(sizeof(foo)) -- Ok
instance: foo* = auto malloc(sizeof(foo)) -- Ok too
```

### Syntax Features
Types and expressions are supported by the nested body that will be inserted above:
```luau
foo: @{ typedata bar(...) function do(): void { ... } } bar = ...
```
will be
```luau
typedata bar(...)
function do(): void { ... }
foo: bar = ...
```