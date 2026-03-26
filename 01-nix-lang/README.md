# 01 -- Nix Language Fundamentals

## Goal

Get fluent enough to read and write `flake.nix` files and understand nixpkgs expressions.
You know FP -- this is mostly syntax and a few Nix-specific idioms.

## Key Concepts

### Everything is an expression

There are no statements in Nix. No `return`, no mutation, no side effects during evaluation.
Every `.nix` file evaluates to a single value (usually an attrset).

### Lazy evaluation

Like Haskell, Nix is lazy. Attributes are only evaluated when accessed.
This means you can have infinite recursion in an attrset and it's fine as long as you
don't access the recursive path.

```nix
# This is valid -- `b` is never evaluated if you only access `a`
let x = { a = 1; b = x.b; }; in x.a
# => 1
```

### Attrsets are the universal data structure

Attrsets are Nix's "object". Packages are attrsets. Derivations are attrsets.
Flake outputs are attrsets. Nixpkgs itself is a giant attrset.

### Functions are always single-argument

Like Haskell, multi-argument functions are curried:
```nix
add = x: y: x + y;
add 1 2  # => 3
```

But the dominant pattern in nixpkgs is attrset destructuring:
```nix
mkServer = { port, host ? "0.0.0.0", ... }: { /* ... */ };
mkServer { port = 8080; }
```

This is how most nixpkgs functions take "named arguments."

### `import` is just evaluation

`import ./foo.nix` evaluates the file and returns the result. If the file evaluates to
a function, you call it: `import ./foo.nix { arg = "value"; }`. This is how nixpkgs
itself works -- `import <nixpkgs> {}` evaluates the nixpkgs expression and calls it.

### No type system

Nix is dynamically typed. No compiler will catch your typos. Errors show up at eval time
with often unhelpful messages. `builtins.typeOf` and `builtins.trace` are your friends.

---

## Exercises

### Exercise 1: REPL exploration

Open a terminal and run:

```bash
nix repl
```

Try these expressions. Predict the result before hitting enter.

```nix
# Arithmetic
1 + 1
10 / 3            # integer division
10.0 / 3          # float division

# Strings
"hello" + " " + "world"
let name = "nix"; in "hello ${name}"
''
  multi
  line
  string
''

# Attrsets
{ a = 1; b = 2; }.a
{ a = 1; } // { b = 2; }
{ a = 1; b = 2; } // { a = 99; }
rec { x = 1; y = x + 1; }
let s = { a = 1; b = 2; }; in s.a + s.b

# Lists
[ 1 2 3 ]
builtins.length [ "a" "b" "c" ]
builtins.head [ 1 2 3 ]
builtins.tail [ 1 2 3 ]
[ 1 2 ] ++ [ 3 4 ]

# Functions
let double = x: x * 2; in double 21
let add = x: y: x + y; in add 1 2
let greet = { name, greeting ? "hello" }: "${greeting} ${name}"; in greet { name = "world"; }

# Builtins
builtins.map (x: x * 2) [ 1 2 3 ]
builtins.filter (x: x > 2) [ 1 2 3 4 5 ]
builtins.attrNames { z = 1; a = 2; m = 3; }
builtins.typeOf 42
builtins.typeOf { }
builtins.typeOf (x: x)
```

### Exercise 2: Write and evaluate `.nix` files

Create `01-nix-lang/basics.nix`:

```nix
# A .nix file that evaluates to an attrset
let
  square = x: x * x;
  numbers = [ 1 2 3 4 5 ];
in {
  squared = builtins.map square numbers;
  evens = builtins.filter (x: builtins.mod x 2 == 0) numbers;
  sum = builtins.foldl' (acc: x: acc + x) 0 numbers;
}
```

Evaluate it:
```bash
nix eval --file ./01-nix-lang/basics.nix
nix eval --file ./01-nix-lang/basics.nix squared
nix eval --file ./01-nix-lang/basics.nix sum
```

### Exercise 3: Attrset manipulation

Create `01-nix-lang/attrsets.nix`:

Write a file that:
1. Defines a function `mergeAll` that takes a list of attrsets and merges them (left to right)
2. Defines a function `mapAttrs` that applies a function to every value in an attrset
3. Uses both to produce a result

Hint: `builtins.foldl'` for the fold, and `builtins.mapAttrs` exists as a builtin.

Try writing `mergeAll` yourself first, then check if `builtins.foldl' (a: b: a // b) {}` does what you expect.

### Exercise 4: Functions calling functions (nixpkgs patterns)

Create `01-nix-lang/patterns.nix`:

This exercises the `callPackage` pattern -- the most important pattern in nixpkgs.

```nix
let
  # Simulating a package set (like nixpkgs)
  pkgs = {
    lib = {
      version = "1.0";
      makeGreeting = name: "Hello, ${name}!";
    };
    stdenv = { system = "aarch64-darwin"; };
  };

  # callPackage: inject dependencies from pkgs into a function
  # This is essentially what nixpkgs does
  callPackage = fn:
    let
      # Get the argument names the function expects
      args = builtins.functionArgs fn;
      # Pull those names from pkgs
      injected = builtins.intersectAttrs args pkgs;
    in fn injected;

  # A "package" definition -- a function that declares its deps
  myPackage = { lib, stdenv }: {
    name = "my-package";
    greeting = lib.makeGreeting "world";
    system = stdenv.system;
    version = lib.version;
  };

in callPackage myPackage
```

Evaluate it and understand what happened. This is a dependency injection system
built from nothing but functions and attrsets. This is the core of how nixpkgs works.

### Exercise 5: Recursive attrsets and laziness

Create `01-nix-lang/laziness.nix`:

```nix
# Explore laziness -- which of these cause infinite recursion?
{
  # 1. This is fine
  test1 = let x = { a = 1; b = x.a + 1; }; in x.b;

  # 2. Will this work? Try to access test2.a and test2.b separately.
  test2 = rec { a = 1; b = a + 1; c = b + c; };

  # 3. What about this?
  test3 = let f = x: if x == 0 then 0 else x + f (x - 1); in f 10;
}
```

Evaluate each attribute individually:
```bash
nix eval --file ./01-nix-lang/laziness.nix test1
nix eval --file ./01-nix-lang/laziness.nix test2.a
nix eval --file ./01-nix-lang/laziness.nix test2.b
nix eval --file ./01-nix-lang/laziness.nix test2.c   # what happens?
nix eval --file ./01-nix-lang/laziness.nix test3
```

---

## When Things Go Wrong

### Common error messages

- `error: undefined variable 'foo'` -- typo in variable name, or forgot `let`, `with`, or `inherit`
- `error: attribute 'foo' missing` -- accessing an attrset key that doesn't exist
- `error: value is a function while a set was expected` -- you forgot to call a function (pass it args)
- `error: infinite recursion encountered` -- you created a cycle in your attrset or let bindings
- `error: syntax error, unexpected '}'` -- usually a missing semicolon. Every binding needs `;`

### Debugging tricks

```nix
# printf debugging
builtins.trace "x is: ${builtins.toString x}" x

# check type
builtins.typeOf someValue

# inspect attrset keys
builtins.attrNames someSet

# in nix repl, use :t to see types
# nix-repl> :t { a = 1; }
```

---

## Key Takeaways

After this exercise you should be able to:
- Read any `.nix` expression and predict what it evaluates to
- Write functions with curried args and attrset destructuring
- Understand `//`, `let-in`, `with`, `inherit`, `rec`
- Understand `import` and the `callPackage` pattern conceptually
- Use `nix repl` and `nix eval` comfortably
- Debug eval errors without panicking

---

## Further Reading

- [Nix language basics (nix.dev)](https://nix.dev/tutorials/nix-language.html)
- [Nix language reference](https://nix.dev/manual/nix/latest/language/)
- [Nix Pills #4-6](https://nixos.org/guides/nix-pills/basics-of-language.html) -- language deep dive
