Now let's move on to the main things.

## Static types
To denote values that are known at compile time, there is the 'static' keyword:
```lua
variable: static integer = 0
```

This keyword means that **the value is known at compile time, but does not mean that it is a constant.** It can be changed if the value is also known at compile time. Also this type can be cast to a type without 'static' (**except function bodies, because of closure realization avoiding**), but not back.
```lua
variable = variable + 1 -- Value will be 1
```

In the case of static typedata, all of its members will also be static.
If the function has a static return type or static modificator, it works like constexpr in C++ - it interprets the function and returns the result of its call.
Particular does not have arrays, but they exist in static form, they can also be converted to non-static pointers.

But be careful!
```luau
variable: static integer = 0
if ... {
    variable = variable + 1 
} else {
    variable = variable + 1
}

-- variable equals 2.
```

In other words, the compiler goes through the entire code linearly (just as you read it—from top to bottom).

However, if you simply write static without the type itself, the value itself will be the type (but it's not any).

That is, code like this will return the type based on the given arguments:

```lua
function sum(left: static, right: static): static {
    return left + right
}
```

"Static" indicates that the code is completely static as it is parsed.

To work with it, there is the each construct, as well as 'static if'.

The each construct allows you to make a foreach loop over a static array, in which case the body of each will be inserted into an equal number of elements in the array, where the value will be replaced by an element of the appropriate index.
```lua
characters: static character[] = "Hello, world"
each char, characters {
    putchar(char)
}
```
After inserting
```lua
characters: static character[] = "Hello, world"
putchar('H')
putchar('e')
putchar('l')
...
```

After inserting
```lua
characters: static character[] = "Hello, world"
putchar('l')
putchar('l')
putchar('l')
...
```

```luau
characters: static character[] = "Hello, world"
each char, characters {
    static if char != 'l' {
        continue
    }

    putchar(char)
}
```


In the case of 'static if', it asks for a static value of the integer type in the expression; if the value is true, it will insert the body; if it is not equal to one, it will insert the body (if with it) of the 'else' block.

### Static function
```luau
function sum(left: static integer, right: static integer): static integer {
    return left + right
}

-- or

static function sum(left: integer, right: integer): integer { -- modifier on a function means that the function MAY return its return type as static
    return left + right
}

foo := sum(2, 3) -- 5

variable := 4
bar := sum(foo, 6) -- It will compile, but the value won't be calculated immediately (if we ignore optimizations, of course)
```

(Even a single static argument converts the function into a type with a "static result.")

The difference between the approaches is that in the first case the function must return a static type, while in the second it does not.
When the compiler sees static modificator on function, it will perform a interpretation with each function call.
**Static functions are strongly recommended to be used in compile-time calculations rather than macros, because functions are evaluated by the interpreter, and macros are evaluated by straight-line parsing, which is slower, especially with recursion.
In functions with static result we can insert code (like in macroses, like inline), but with function calls. That's reason why functions with static return type don't exist in translated code. They also more slower than just static functions because parsing with macroses speed.**

**An important characteristic!**

The function interpreter cannot know for certain when to interpret and when not to. Consequently, it first attempts to interpret the function, and if that fails, it simply stops. This can lead to an unexpected effect:

```luau
counter: static integer = 0

static function sum(left: integer, right: integer): integer {
    counter = counter + 1
    return left + right
}

-- Expected:
sum(2, 3) -- counter = 1
sum(foo, 3) -- counter = 1 (still)
-- But counter = 2

static function sum(left: integer, right: integer): integer {
    if left.interpretation().is_static() && right.interpretation().is_static() 
    {
        counter = counter + 1
    }

    return left + right
}
```

I'll note that the compiler always attempts to interpret functions on every call. This means that even if all arguments are non-static, it will still attempt to compile them.

```luau
function object_name(right: static word): static word {
    return !<__internal_ right>
}

function typedata_inst(right: static word, argument: static any): static concrete {
    return object_name(right)(argument)
}

typedata __internal_foo(value: integer)
value := typedata_inst(foo, 123)
```
Functions with static return type can be overloaded:
```luau
prototype function print_string(content: character*): void 
prototype function print_integer(content: integer): void 
prototype function print_float(content: float): void 

function print(content: character*): static void {
    print_string(content)
}

function print(content: integer): static void {
    print_integer(content)
}

function print(content: float): static void {
    print_float(content)
}

print(1)
print(1.2f)
print("Hello, world")
```

**But, static function with static return type it is simply inserting, still with macros speed, without required static result and without translating into C.**
### Built-in functions and types
The parser adds a set of built in functions and types:
* `language::statement` - is a representation of statement ast
* `language::expression` - is a representation of expression ast
* `language::token` - is a representation of token
* `language::statements(const static character[]): static language::statement[]` - returns statements of the function with the given name.
* `language::statements(const static (...): static): static language::statement[]` - returns statements of the function.
* `language::defined(const static character[]): integer` - returns if defined any instance with this name in scope
* `language::literally(...): static language::token` - receives tokens as input and returns an array of the created token structures.
    **If you need to write the right bracket symbol, then '/)'_**
* `language::insert(const static language::statement[]): void` - inserts a set of statements
* `language::insert(const static (...): static): void` - inserts a body of function
* `language::insert(const static language::token[]): void` - inserts a set of tokens
* `language::is_statement(): void - whether the call in the current context is in a statement or in an expression
* `language::error(const static character*): void` - throw user critical error with custom message. Lated in static functions.
* `language::warning(const static character*): void` - throw user warning with custom message. Lated in static functions.
* `language::word(const static type): static word` - converts the type to word. character* => 'pointer_character'

Built-in functions for base **static** types:
* character*
    * length(): integer - string length

If you need to store the value of some internal types at runtime, you will have to create typedatas yourself.

## Macroses
The language allows you to create complex macros. You can insert the necessary pairs of words, arguments (with type expansion), as well as special settings into macros, while being convenient, concise and simple.

```lua
syntax add [left: integer] [right: integer] {
     left + right
}

print(#add 2 2)
```

For the sake of macros hygiene, it is possible to create anonymous variables, functions, etc. using the '~' sign.
```lua
syntax some_macros {
    ~variable = 2 -- The variable name will not collide with others (if there is an anonymous variable with the same name in other syntax, there will be no problems).
    print(~variable)
}
```

Also, **you can't take references from macro variables, but you can take references from anonymous variables just like you can from temporary variables:**
```luau
syntax ref [value: const any] {
    @{
        ~temp = value
    }

    &~temp
}
```

The syntax pattern declaration terminator is the '{' character. Сharacter '}' is not allowed in the pattern. The macro body is also surrounded by '{' and '}' characters, so you need to be careful with things like this:

```
syntax my_end {
    }
}
```

The above construct won't work: It treats the macro as an empty, and when attempting to read the next statement, it will simply encounter some '}' (
If the nesting level is at the macro level) character and logically throw an error. **But! Constructions with properly closed brackets will work correctly, and there will be no problems**.

But if you need use curlies in syntax pattern, you can use:
```
syntax Some [{] cool! [}]{
    ...
}
```

In this case, the closing curlies must be grammatically correct.

Sometimes we need to get a set of tokens.
The `static language::token[]` type allows you to get tokens as an array via `language::literally` ([language::literally(foo)], ...), but also tokens as is:
```luau
syntax call([body: static language::token[]) {
    foo(ptcl_insert(body))
}

#call(1, 2, 3, 4, 5) -- foo(1, 2, 3, 4, 5)
```

**If the macro's argument passed with type 'static language::token[]' without tokens after it, it will expect it as an array; if it does, it will try to get the tokens as is.**

More complicated example:
```luau
syntax object_name [name: static word] {
	!<__object_ !name>
}

syntax object [name: static word] [{]  [variables: ...] [}] with [body: static (): void] {
	~typedata_name: static word = #object_name(name)
	typedata !~typedata_name(language::insert(variables))
	type !name: !~typedata_name {
		language::insert(language::statements(body))
	}
}

syntax create [name: static word]([arguments: ...]) {
	@{
		~instance := (!name) #object_name(name)(!none)
		~instance.constructor(language::insert(arguments))
	}

	~instance
}

syntax delete [name: any] {
	name.destructor()
}

function main(): integer {
	#object dog {
		name: character*,
		years: integer,
		created: integer
    } with {
		function constructor(self, name: character*, years: integer): void {
			self.name = name
			self.years = years
			self.created = 1
		}

		function destructor(self): void {
			self.created = 0
		}

		function speak(self): void {
			printf(self.name)
		}
	}

	instance := #create dog("Tom", 12)
	instance.speak()

	#delete instance
	return 0
}
```

Personally, I find that macro example inelegant, so we can implement it more cleanly using function-like macros and types. The essence of function-like macros is that they operate like standard macros but resemble functions. The difference between them and static functions is that static functions have their own scope, whereas macros do not; for instance, a type declaration inside a static function remains local scope to that function, unlike in a standard macro (or a function-like macro).

```luau
type oop {
	function object_name(name: static word): static word {
		return !<__object_ !name>
	}

	macro function define(name: static word, variables: static (): void, body: static (): void): static void {
		typedata_name: static word = oop::object_name(name)
		typedata !typedata_name(language::insert(variables))
		type !name: !typedata_name {
			language::insert(language::statements(body))
		}
	}

	function create(name: static word): static {
		instance := (!name) oop::object_name(name)(!none)
		instance.constructor(language::insert(arguments))
		return instance
	}

	function delete(name: static): static void {
		name.destructor()
	}
}

function main(): integer {
	oop::define(
		dog,
		{
			name: character*,
			years: integer,
			created: integer
		},
		{
			function constructor(self, name: character*, years: integer): void {
				self.name = name
				self.years = years
				self.created = 1
			}

			function destructor(self): void {
				self.created = 0
			}

			function speak(self): void {
				printf(self.name)
			}
		}
	)

	instance := oop::create dog("Tom", 12)
	instance.speak()

	oop::delete(instance)
	return 0
}
```

### Deferred parsing of function bodies
```luau
body: static (): void = { ... }
```

At first glance, it might seem that the body value is already set to the body when parsed and will be inserted upon use, but this is not the case. From the parser's perspective, this simply means storing the body tokens and then parsing the body when calling the ptcl_get_statements function.
But the question arises: why is this necessary? This feature allows one to construct function bodies with a separate context:
```luau
syntax exceptional [body: static (): void] {
	~new_body: static (): void = {
		syntax deref([T: static type]) [value: *] {
			@{
				if value == null {
					return none
				}
			}

			*((!T*) value)
		}

		language::insert(language::statements(body))
	}

	language::insert(language::statements(~new_body))
}

function main(): integer {
	#exceptional {
		bar: some_type* = ...
		foo := #deref(>some_type)(bar)
	}

	return 0
}

...

function main(): integer {
	bar: some_type* = ...
	if bar == null {
		return 0 -- Because 'none'
	}

	foo := *((some_type*) bar)
	return 0
}
```

But static bodies have a special feature: they MUST have variable names in the signature, and the names themselves are part of it, meaning they are mandatory and unchangeable.
```luau
static (foo: integer): integer -> static (bar: integer): integer -- not allowed, different names.
```

Example:
```luau
static function filter(lambda: static (element: integer): integer): static integer {
    function ~unique(element: integer): integer {
        language::insert(language::statements(lambda))
    }

    -- loop { if (~unique(entities[i])) { return ... } }
    return -1
}

filter((element: integer) { if element == 3 { return 1 } })
```

We immediately see the problem: element is a required name, but we can:
```luau
static function filter(lambda: static (~element: integer): integer): static integer {
    function ~unique(~element: integer): integer {
        language::insert(language::statements(lambda))
    }

    -- loop { if (~unique(entities[i])) { return ... } }
    return -1
}

filter((foo: integer) { if foo == 3 { return 1 } })
```

This way, we specify that the name is optional; the main thing is that it exists, and that's all. If we still need to cast the function type, then:
```luau
-- foo - static (foo: integer): void
-- bar := (static (foo: integer, bar: integer): void) foo
```

In this case, the context of the foo variable is preserved and we can do such a cast, but we cannot step back.

### Word type
In macros, you can specify the type 'word', then to pass the value you will simply need to write the word:
```luau
syntax let [name: word] {
    !name:
}

#let x = 2
```
With the help of the '!' sign, we understand that we want to substitute a word; if we need to substitute two words into one, we can use the construction:
```luau
!<__internal_name !name> 
```

### Undefine
Particular allows undefine instance at the parsing stage. In case of translation it will remain:
```ts
function foo(): void { ... }
undefine foo

foo() -- Unknown function
```

Or: 
```luau
syntax gc [body: static (): void] 
{
    ~new_body: static (): void =    
    {
        undefine malloc
        static function malloc(size: integer): static pointer { ... }
        language::insert(language::statements(body))
        —- free_allocated()
        undefine malloc
        prototype function malloc(size: integer): pointer
        —— allocate memory with references
    }

   ptcl_insert(ptcl_get_statements(~new_body))
}

#gc {
    v := malloc(128)
}
```
### Unsyntax
The 'syntax' construct allows us to insert a block of code where there will be no checks for the use of macros. In this case, parsing the code inside will be much faster and safer.

```lua
syntax bar {
    ...
}

unsyntax {
    variable := 2
    #bar -- Unknown statement
}
```

### Syntax 'this'
With this macro we can insert some tokens after the caller but with '^' symbol. The caller can be either a function or import. Example of usage:
```lua
-- some_api.ptcl
global typedata __generated_by_macros(...)

syntax [this] {
    undefine __generated_by_macros
}

-- user.ptcl
^import some_api
-- Generated:
-- undefine __generated_by_macros

instance := __generated_by_macros(...) -- Unknown typedata
```
### Isolated body
```luau
syntax bar {
    type foo: character* {
        function complex(): void {
            variable := "Hello, world!"
            self = variable
        }
    }
}
```

There's a subtle error in the example above. When inserting a list type, its functions will create closures (since we're using it in a function, meaning the define will be inside it). But inside our function, there may be variables with the same names as in the outer scope, and there will be a double declaration error.

```luau
function main(): void {
    variable := 2
    #bar -- Error! Redeclaration 'variable'
}
```

While this can be solved with anonymous variables, it's not a pretty solution. However, we can do this:
```luau
type foo: character* isolated {
    function complex(): void { -- 'isolated' cannot be applied to functions of types
        variable := "Hello, world!"
        self = variable
    }
}
```

Now there won't be any problems. Closures will be ignored during translation, and during parsing, the type will be inserted into the current file's scope (not the global one).

### Practical example of syntaxes
```luau
syntax list([T: any]) { -- If not type
    error("Except type")
}

syntax list([T: static type]) {
    @{
        ~type_name: static word = !<__list_ word(T)>
        static if not ptcl_defined(~type_name) {
            global typedata !<!~type_name _object>(...)
            global type !~type_name: list { function at(index: integer): !T { ... }  }
        }
    }

    !~type_name
}

list: #list(>integer) = ...

-----

list: @{ global typedata __list_integer(...) global type list_integer: list { ... } } list_integer = ...

-----

global typedata __list_integer(...) 
global type list_integer: list { ... }

list: list_integer = ...

-- The order of syntax definition is important in this case because the parser looks for similar syntaxes from the end.
-- Example:
-- variable: #list(>integer)
-- list([T: static type]) - Found
-- list([T: any]) - Ignored

-- variable: #list(123)
-- list([T: static type]) - Does not match
-- list([T: any]) - Found

-- But even better:
-- syntax list([something: static any]) {
--     static if something is not >static type {
--         ptcl_error("Except type")
--     }
-- 
--     ~T: static type = (static type) something
--     ...
-- }
}
```

### What with static compile-types?
In fact, compile types themselves can't be static, but we can implement them.
Static types can also have a constructor for converting to a non-static type. This code will be inserted before the converter (the function that accepts the non-static type).
```luau
-- Let's take the previous example
typedata list_integer_object(static_array: static integer[] = [], entities: integer*, capacity: size_t, ...)
type list_integer: list_integer_object { ... }

-- Compilation types can have the same name as the original
-- In the case of casting from static to unstatic, the original version (non-static) will be selected.
type list_integer: static up list_integer_object {
    list_integer(): list_integer_object {
        self.entities = malloc(self.capacity * sizeof(integer))
        self.entities[0] = self.static_array[0]
        ...
        return self
    }

    static function add(const self, entity: integer): void {
        entity.static_array.add(entity)
    }

    static function at(const self, index: integer): integer {
        if (index > self.length - 1) {
            language::error("Index out of bound range")
        }

        return self.static_array[index]
    }

    ...
}

foo: static #list(>integer) = #list(>integer)(1, 2, 3)
foo.at(1) -- Ok
bar: #list(>integer) = foo -- Autocast
```

But! If we pass a value to a function that is cast to a non-static and const type or to a non-static if statement with the same effects, the passed variable becomes non-static.

```luau
function do(value: #list(>integer)): void {
    value.add(...)
}

do(foo) -- Now foo non-static

...

if bar > 1 {
    foo.add(...) -- Now foo non-static (this call is unstatic too)
}
```

Or:
```luau
foo := (static bar) 123

if ... {
    foo = (bar) 123
}
```

We can also mark a static type as 'auto' (if there is a non-static option), which means that if the variable type is specified as such, the compiler will make it static:
```luau
-- Previous example
type list_integer: up list_integer_object { ... }
auto type list_integer: up static list_integer_object { ... }

foo: list_integer = ... -- foo: static list_integer 

-- But
typedata bar(entities: list_integer) -- entities: list_integer 
```

This allows us to take full advantage of static optimizations without always specifying 'static'.

If we want the same logic as simple static types, then:
```luau
type counter: static integer {
    counter(): static integer
    {
        return self -- E
    }

    function add(self): static void
    {
        self = self + 1
    }

    function count(const self): static integer
    {
        return self
    }
}

instance := (counter) 0
instance.add()

if ... {
    instance.add()
} else {
    instance.add()
}

counted := instance.count() -- 3
```

## Why do static types work differently than primitive types?
Let's imagine a scenario where primitives act like complex types: 
```luau
variable: static integer = 0
variable = 1
if ... {
    variable = 2
} else {
    variable = 3
}

-- Now "variable" is non-static and still equals one. This is useless.
```
This simply doesn't make sense. It's nothing more than simple optimizations.

How it works now:
```luau
variable: static integer = 0
variable = 1
if ... {
    variable = 2
} else {
    variable = 3
}

-- Now "variable" is static and is third. This is more than simple optimizations.
```

If static simply meant "compile-time evaluation, as is the case everywhere," then these would simply be auto-evaluated assignments, which many optimizers already do, which would be meaningless. In particular, static variables allow deeper insight into the context itself and don't interact with the runtime code.

If we still need a constexpr analogue, then simply use "const static" (costat)
```luau
value: costat integer = get_version()
value = 123 -- Error 
```

### `static` Contexts in Particular

The `static` keyword in Particular has several distinct meanings that form the core of its compile-time programming model. Here is a complete breakdown:

| Context | Syntax Example | Behavior & Compilation | Primary Purpose | Key Differentiator |
| :--- | :--- | :--- | :--- | :--- |
| **Static Variable/Value** | `val: static integer = 0` | The value is known and **mutable at compile-time**. Acts as a compile-time state cell. | Compile-time logic, stateful meta-programming. | Mutable compile-time state. The core of the "code=behavior" paradigm. |
| **Static Function (Modifier)** | `static function calc(x: integer): integer` | The function **can be evaluated** at compile-time if *all* arguments are static. Its body may appear in the final output. | Flexible compile-time/runtime computations. | **Conditional** evaluation. It's a function that *can* run at compile-time. |
| **Function with Static Result** | `function id(x: integer): static integer` | The function is **always inlined** at the call site. No corresponding C function is generated; only its expanded code exists. | Hygienic, typed macros. Zero-cost abstractions. | **Guaranteed** inlining. It's a "smart macro" with type safety. |
| **Static Function with Static Result** | `static function id(x: integer): static integer` | The function is **always inlined** at the call site but without static return value requesting. No corresponding C function is generated; only its expanded code exists. | Hygienic, typed macros. Zero-cost abstractions. | **Guaranteed** inlining. It's a "smart macro" with type safety. |

## Providers and Generators
The example with the list is quite large and inconvenient in practice, but there is a solution in the form of "providers". They can be used for any operator "name".
A "name" is any place where you can write a "word", an "anonymous word", or a combination of "words". The name of the function, structure, or type is suitable for this. But, for example, the function argument is not suitable because it is part of the instruction. Suppliers provide us with the opportunity to add generation of something when contacting them with the appropriate parameters. On the first request, it will replace the supplier as the main text of the instruction, and on the next it will replace it with the last expression or type. It should also be noted that as long as the name is in scope, the same expression or type will be behind it. That is, for example, the function is global, then its provider will return the same function everywhere.

```luau
global type list provider(T: static type) { 
    :  @{ 
            const static ~name := !<__list_object_ word(T)> 
            typedata !~name(...)
        } !~name

    { 
        function get(const self, index: integer): !T { ... }
        static global function create(): static !T { ... }
        static global function create(capacity: integer): static !T { ... }
    }
}

value := list(integer)::create(256)

global function print provider(T: static type) {
    (value: !T): void {
        if T is integer {
            printf("%d", value)
        }
    }
}

print(integer)(2)

variable provider(target: static any) {
    @{ 
        const static ~name := !<variable_ word(type(target))> 
        !~name := target
    }

    !~name
}

print(integer)(variable(23))
```

But if you still need generation for each request, then you can use “generators”:
global type list generator(T: static type) { ... }

## Static members in typedata
Typedatas can have static members.
It won't be present in the translated code. If the typedata itself consists only of static types, it won't be present. If a function consists of only one non-static type, and the others are static, the typedata will be inlined into that non-static type during translation. By this, we can have a very interesting feature:

```luau
-- It's not destroyed by default
typedata string_data(static_content: static character* = "", content: character*, is_freeable: static integer = 1, is_destroyed: static integer = 0)

auto type string: static string_data {
    string(allocator: (size: integer): character*): string {
        if allocator != null {
            self.content = allocator(self.static_content.length() * sizeof(character))
        }
        else {
            self.content = self.static_content
        }

        return self
    }

    static function length(const self): integer {
        return self.static_content.length() -- All built-in function for primitive types soon
    }

    static function destroy(self): void {
        language::error("It's not freeable")
    }
}

type string: string_data {
    function length(const self): static integer {
        static if self.is_destroyed {
            language::warning("It's freed")
        }

        return strlen(self.content)
    }

    function destroy(self): static void {
        -- It must be static T, because the self is prototype static without it
        static if not self.is_freeable {
             language::warning("It's not freeable")
        }

        self.is_destroyed = 1
        free(self.content)
    }
}

---

foo := (string) "Hello, world"-- foo: static string

function bar(value: string): void {
    -- value.is_destroyed == 0 by default
    value.destroy() -- Nothing
}

-- But

static function bar(value: string): void {
    -- value.is_destroyed == 0 by default
    value.destroy() -- We will get warning on calling, but not on defining
}

bar(foo(malloc)) -- foo is unstatic now
foo.destroy() -- foo.is_destroyed == 0 by default. Nothing.
```

Note: The parser handles static members the same way it handles regular assignment, that is, directly. If all structure members are static, the parser makes the variable static when assigning it (regardless of whether there's a static type modifier or auto-inference).

## Compile-time directive
We currently know that `static if` can be used in statements and expressions (incidentally, if a standard `if` has a static condition, it is inserted into the code as-is, effectively behaving just like `static if`); however, we sometimes need to inject code into definitions, types, or names. This is where `static if` comes into play during compilation.

Any definition—whether a type or a function—consists of a declaration and a definition body (you may have noticed that a provider essentially defers the definition body while retaining the declaration), but sometimes we need to create different definitions based on a condition:

```luau
typedata pair
    static if sizeof(T) > 4 {
        (extra: integer)
    } else {
        (extra: char)
    }
```

In essence, such an `if` operates on tokens rather than on an expression or a body.

This also works for names and types (name example):
```luau
function 
  static if is_javascript
  {
    print
  }
  else
  {
    log
  }
  (content: character*): void
{
    ...
}
```