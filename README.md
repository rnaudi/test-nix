# Nix Study Plan

> Learning Nix as a deterministic build & release tool on macOS.
> Not NixOS. Not home-manager. Nix as a package manager, build system, and CI/CD infrastructure tool.

## Structure

Each directory is a self-contained exercise with its own README explaining the concept,
the "old way" pain point, the Nix approach, and hands-on tasks.

```
test-nix/
  README.md                    <- You are here. Theory, cheatsheet, gotchas.
  01-nix-lang/                 <- Nix language fundamentals
  02-derivations/              <- Derivations & the store (core mental model)
  03-flakes/                   <- Flakes: inputs, outputs, lock, composition
  04-devshell/                 <- DevShells & direnv
  05-packaging/                <- Package Go, Rust, Node projects
  06-docker/                   <- dockerTools: Nix closures -> OCI images
  07-caching-and-ci/           <- Binary caching, Cachix, CI pipelines
  08-distributed-builds/       <- Remote builders, build farms, test caching
```

---

## Pacing

~1-2 hours/week. Some weeks will take longer -- especially 02 (derivations) and 05 (packaging).
That's normal. Nix has a genuinely steep learning curve. Don't rush through the conceptual
weeks just to get to the exercises.

---

## Why Nix Is Hard (honestly)

This section exists so you don't blame yourself when things break. These are known issues.

- **Error messages are terrible.** Cryptic eval errors, unhelpful stack traces. Debugging is
  mostly "stare at it and re-read the expression." This is a real tooling gap, not a skill issue.

- **Documentation is fragmented.** The Nix manual, Nixpkgs manual, nix.dev, the wiki, Discourse,
  random blog posts -- they often describe different eras of Nix (pre-flakes vs flakes,
  `nix-env` vs `nix profile`). Trust nix.dev and the official manuals first.

- **Two CLIs coexist.** Old: `nix-build`, `nix-shell`, `nix-env`. New: `nix build`, `nix develop`,
  `nix flake`. Flakes are still "experimental" despite being the de facto standard. Many tutorials
  mix both. This plan uses the new CLI + flakes exclusively.

- **The language is simple but nixpkgs is not.** Nix the language is ~15 builtins and some syntax.
  But nixpkgs is 300k+ lines of Nix with deep abstraction layers: `stdenv`, `mkDerivation`,
  `callPackage`, `override`, `overlays`, fixpoints. Understanding the language != reading nixpkgs.

- **Debugging builds is painful.** Derivation fails? You're in a sandbox with no network,
  unfamiliar `/nix/store` paths, and walls of build log output. `nix develop` helps but it's
  a different workflow.

- **macOS is second-class in some areas.** Darwin-specific build failures, missing frameworks,
  sandbox differences vs Linux. You will hit these. It's not you, it's the ecosystem.

- **Eval performance at scale.** On large flakes, `nix eval` / `nix flake show` can take
  seconds to minutes. Known scaling issue.

---

## Nix Language Cheatsheet

> Grows as you learn. Add to this as you go.

### Types

```nix
# Primitives
"hello"                    # string
''multi
  line''                   # multiline string (indentation is stripped)
42                         # integer
3.14                       # float
true false                 # booleans
null                       # null
/path/to/file              # path (resolved relative to the .nix file)
./relative/path            # relative path

# Compound
{ a = 1; b = 2; }         # attribute set (like a dict/map/record)
[ 1 2 3 ]                 # list (note: no commas)
x: x + 1                  # function (lambda)
```

### Key Syntax

```nix
# let binding (like Haskell let...in)
let
  x = 1;
  y = 2;
in x + y
# => 3

# attribute set access
{ a = 1; b = 2; }.a
# => 1

# nested attribute sets
{ a.b.c = 1; }
# => { a = { b = { c = 1; }; }; }

# with: brings attrset keys into scope
with { a = 1; b = 2; }; a + b
# => 3

# inherit: shorthand for x = x
let x = 1; in { inherit x; }
# => { x = 1; }

# inherit from another set
let s = { a = 1; b = 2; }; in { inherit (s) a b; }
# => { a = 1; b = 2; }

# // merge (shallow, right wins)
{ a = 1; b = 2; } // { b = 3; c = 4; }
# => { a = 1; b = 3; c = 4; }

# rec: self-referential attribute set
rec { x = 1; y = x + 1; }
# => { x = 1; y = 2; }

# string interpolation
let name = "world"; in "hello ${name}"
# => "hello world"

# if-then-else (expression, not statement)
if true then "yes" else "no"
# => "yes"
```

### Functions

```nix
# single arg
x: x + 1

# multiple args (curried, like Haskell)
x: y: x + y

# pattern matching on attrsets (very common in Nix)
{ a, b }: a + b

# with defaults
{ a, b ? 0 }: a + b

# with extra args allowed
{ a, b, ... }: a + b

# named pattern
args@{ a, b }: a + b + args.a
```

### Builtins (most common)

```nix
builtins.map (x: x * 2) [ 1 2 3 ]     # => [ 2 4 6 ]
builtins.filter (x: x > 1) [ 1 2 3 ]   # => [ 2 3 ]
builtins.attrNames { a = 1; b = 2; }    # => [ "a" "b" ]
builtins.hasAttr "a" { a = 1; }         # => true
builtins.length [ 1 2 3 ]               # => 3
builtins.toString 42                     # => "42"
builtins.import ./file.nix              # evaluate another .nix file
builtins.fetchurl { ... }               # fetch a URL
builtins.trace "debug" expr             # print during eval (printf debugging)
builtins.typeOf expr                    # => "string", "int", "set", "list", etc.
```

### Nix vs Haskell Quick Map

| Haskell           | Nix                          |
|-------------------|------------------------------|
| `let x = 1 in`   | `let x = 1; in`             |
| Records           | Attribute sets `{ }`         |
| `<>` (mappend)    | `//` (shallow merge)         |
| Pattern matching  | `{ a, b }: ...`             |
| `$`               | Not needed (auto-curried)    |
| Type system       | None. Dynamic. Good luck.    |
| Laziness          | Same. Everything is lazy.    |
| `where`           | Not available, use `let-in`  |

---

## Commands Cheatsheet

> New CLI (flakes-based) only. Add to this as you learn new commands.

### REPL & Eval

```bash
nix repl                              # interactive REPL
nix repl nixpkgs                      # REPL with nixpkgs loaded (try: lib.version)
nix eval --expr '1 + 1'              # evaluate a Nix expression
nix eval --file ./foo.nix             # evaluate a .nix file
nix eval .#foo                        # evaluate flake output 'foo'
```

### Building

```bash
nix build .                           # build the default package from flake.nix
nix build .#packageName               # build a specific package
nix build --print-build-logs          # show build output (short: -L)
nix build --rebuild                   # force rebuild even if cached
nix log .#packageName                 # show build log of a derivation
```

### Dev Shells

```bash
nix develop                           # enter the default devShell
nix develop .#shellName               # enter a named devShell
nix develop --command bash            # enter with specific shell
```

### Flakes

```bash
nix flake init                        # create a basic flake.nix
nix flake show                        # show all outputs of a flake
nix flake metadata                    # show flake inputs and their revisions
nix flake lock                        # generate/update flake.lock
nix flake update                      # update all inputs to latest
nix flake update nixpkgs              # update a specific input
nix flake check                       # run checks defined in the flake
```

### Store Inspection

```bash
nix path-info .#packageName                  # show store path
nix path-info --closure-size .#packageName   # show total closure size
nix-store -q --tree <store-path>             # dependency tree
nix derivation show .#packageName            # show the derivation (.drv)
nix-store --gc                               # garbage collect unused store paths
nix store gc                                 # same, new CLI
```

### Debugging

```bash
nix eval --expr 'builtins.trace "here" 42'   # printf debugging during eval
nix develop .#packageName                     # get interactive shell in build env
nix build .#pkg --keep-failed                 # keep build directory on failure
nix log .#pkg                                 # read build logs
```

---

## Gotchas & Pain Points

> Add to this as you hit issues. This section is as valuable as the cheatsheet.

### macOS-Specific

- (add issues as you encounter them)

### General

- (add issues as you encounter them)

---

## Resources

### Primary (trust these)

- [nix.dev](https://nix.dev/) -- Official tutorials and guides (best starting point)
- [Nix Reference Manual](https://nix.dev/manual/nix/latest/) -- CLI and language reference
- [Nixpkgs Manual](https://nixos.org/manual/nixpkgs/stable/) -- Package builders, stdenv, language-specific tools
- [Zero to Nix](https://zero-to-nix.com/) -- Beginner-friendly intro by Determinate Systems
- [Nix Pills](https://nixos.org/guides/nix-pills/) -- Deep dive into Nix internals (older, pre-flakes, but excellent for the model)

### Community

- [NixOS Discourse](https://discourse.nixos.org/) -- Best place to search for answers
- [Nixpkgs source on GitHub](https://github.com/NixOS/nixpkgs) -- When docs fail, read the source

### Advanced / CI / Infra

- [Cachix](https://www.cachix.org/) -- Binary cache service
- [Hercules CI](https://hercules-ci.com/) -- Nix-native CI
- [Garnix](https://garnix.io/) -- Nix-native CI (simpler)
- [FlakeHub](https://flakehub.com/) -- Flake registry by Determinate Systems
- [nix2container](https://github.com/nlewo/nix2container) -- Alternative to dockerTools for OCI images

---

## Exercise Log

| # | Directory | Topic | Status |
|---|-----------|-------|--------|
| 01 | `01-nix-lang/` | Nix language fundamentals | Not started |
| 02 | `02-derivations/` | Derivations & the store | Not started |
| 03 | `03-flakes/` | Flakes deep dive | Not started |
| 04 | `04-devshell/` | DevShells & direnv | Not started |
| 05 | `05-packaging/` | Package Go, Rust, Node projects | Not started |
| 06 | `06-docker/` | dockerTools: closures -> OCI images | Not started |
| 07 | `07-caching-and-ci/` | Binary caching, Cachix, CI pipelines | Not started |
| 08 | `08-distributed-builds/` | Remote builders, build farms, test caching | Not started |
