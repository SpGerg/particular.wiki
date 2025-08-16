## Language syntax
In general, the syntax of the language is similar to JavaScript, but with strict static typing and memory management.

### Variables
Unlike the C programming language, variables in Particular can be declared only once. There are two declaration options:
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
* [return_type]([arguments]) - [return_type] (?*)([arguments])
* character - char,
* long - long,
* double - double,
* float - float,
* integer - int,
* void - void.

Creating a pointer type is the same as in C.

### Functions
Creating functions is the same as in TypeScript:
```ts
function foo(name: character*): void {
    ...
}
```

The language also supports functions within functions, in which case the translator will create the function separately, naming it in the format [parent(s)]_[name], and the parent(s) variables will be added to the first arguments as pointers.

### Typedatas
There is a syntax for declaring structures:
```ts
typedata bar(name: character*, union(...))
```

When adding typedata, the translator creates an alias for them: typedef struct [name] {...} [name]; (Will probably be removed, and just struct)

