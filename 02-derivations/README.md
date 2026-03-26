# 02 -- Derivations & The Store

## Goal

Understand the core abstraction of Nix: derivations and the content-addressed store.
This is the most important exercise in the entire plan. Everything else builds on this.

## Key Concepts

### What is a derivation?

A derivation is a specification for building something. It's a pure function:

```
inputs (source code, dependencies, build script) -> /nix/store/<hash>-<name>
```

The `<hash>` is computed from ALL the inputs. Same inputs = same hash = same output.
This is why Nix builds are reproducible and why caching works.

A derivation is NOT a build. It's a BUILD PLAN. Nix evaluates the expression to produce
a `.drv` file (the plan), then builds it (executes the plan).

### The two-phase model: eval vs build

This is critical to understand.

**Phase 1: Evaluation** (pure, no side effects)
- Nix evaluates your `.nix` expressions
- Resolves all the `import`, function calls, attrset merges
- Produces `.drv` files in `/nix/store/` -- these are the build plans
- No building happens yet. No compilation, no downloading.

**Phase 2: Build** (sandboxed execution)
- Nix reads the `.drv` files
- For each, checks if the output already exists in the store (cache hit)
- If not, executes the build in a sandbox: no network, no access to host filesystem
- Puts the result in `/nix/store/<hash>-<name>/`

This separation is why Nix can:
- Know what to build before building anything
- Cache builds by content hash
- Distribute builds to remote machines (send the `.drv`, get the output back)

### The Nix store

`/nix/store/` is a content-addressed filesystem. Every path looks like:

```
/nix/store/4xwv7cs66rjinm0gkap6rmadkf1hjbmx-hello-2.12.1
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^
           hash of ALL inputs               name + version
```

The hash includes: source code, compiler version, build flags, ALL dependencies (transitively).
Change one byte of one dependency and the hash changes. This is how Nix guarantees reproducibility.

### Closures

A **closure** is a derivation output plus ALL its runtime dependencies (transitively).
When Nix builds a Docker image or deploys a package, it copies the closure -- everything
needed to run the program, nothing more.

This is why Nix Docker images are small: they contain exactly the closure, not "everything
that was installed during the build."

---

## Exercises

### Exercise 1: A raw derivation from scratch

Create `02-derivations/raw.nix`:

```nix
# The rawest possible derivation -- using the builtins.derivation function directly.
# You almost never do this in practice, but it shows what's really happening.
derivation {
  name = "hello-raw";
  builder = "/bin/sh";
  args = [ "-c" "echo 'Hello from a raw derivation!' > $out" ];
  system = builtins.currentSystem;
}
```

Build it:
```bash
nix-build ./02-derivations/raw.nix
cat result
```

Now inspect what Nix actually produced:
```bash
# Show the .drv file (the build plan)
nix derivation show ./02-derivations/raw.nix

# Show the store path
nix-build ./02-derivations/raw.nix --no-out-link
```

### Exercise 2: stdenv.mkDerivation

The raw `derivation` builtin is too low-level. In practice, everyone uses `stdenv.mkDerivation`
which provides a standard build environment (a shell, coreutils, a C compiler, make, etc.).

Create `02-derivations/hello.c`:

```c
#include <stdio.h>

int main() {
    printf("Hello from a Nix-built C program!\n");
    return 0;
}
```

Create `02-derivations/hello.nix`:

```nix
let
  pkgs = import <nixpkgs> {};
in
pkgs.stdenv.mkDerivation {
  pname = "hello-nix";
  version = "0.1.0";

  # src can be a local path, a fetchurl, a fetchFromGitHub, etc.
  src = ./.;

  # Build phases: unpackPhase -> patchPhase -> configurePhase -> buildPhase -> installPhase
  # mkDerivation provides defaults for all of these. You override what you need.
  buildPhase = ''
    gcc hello.c -o hello
  '';

  installPhase = ''
    mkdir -p $out/bin
    cp hello $out/bin/hello
  '';
}
```

Build and run:
```bash
nix-build ./02-derivations/hello.nix
./result/bin/hello
```

### Exercise 3: Inspect the store

After building, explore what Nix created:

```bash
# What's in the store path?
ls -la result
ls -la result/bin/

# Where does result point?
readlink result

# What are the runtime dependencies?
nix-store -q --references $(readlink result)

# Full dependency tree
nix-store -q --tree $(readlink result)

# Total closure size (everything needed to run this)
nix path-info --closure-size $(readlink result)

# Compare: closure size of a "hello world" vs a real package
nix path-info --closure-size $(nix-build '<nixpkgs>' -A hello --no-out-link)
```

### Exercise 4: Content addressing in action

Rebuild the same derivation and verify the hash is identical:

```bash
# Build once
nix-build ./02-derivations/hello.nix -o result1

# Build again
nix-build ./02-derivations/hello.nix -o result2

# Same store path?
readlink result1
readlink result2
# They should be identical.
```

Now change one character in `hello.c` (add a space in the printf string) and rebuild:

```bash
nix-build ./02-derivations/hello.nix -o result3
readlink result3
# Different store path. Different hash. Because the input changed.
```

This is the fundamental insight: **the hash captures the entire build graph.**

### Exercise 5: The sandbox

Try to make a derivation that accesses the network or host filesystem:

```nix
# 02-derivations/sandbox-test.nix
let
  pkgs = import <nixpkgs> {};
in
pkgs.stdenv.mkDerivation {
  pname = "sandbox-test";
  version = "0.1.0";
  src = ./.;

  buildPhase = ''
    # Try to access the network -- this will fail in the sandbox
    curl https://example.com > /dev/null 2>&1 || echo "Network blocked (expected)"

    # Try to read from the host filesystem
    cat /etc/hostname 2>/dev/null || echo "Host filesystem blocked (expected)"

    # Try to read an environment variable from the host
    echo "HOME is: $HOME"
    echo "USER is: $USER"

    echo "sandbox works" > output.txt
  '';

  installPhase = ''
    mkdir -p $out
    cp output.txt $out/
  '';
}
```

Build it with `-L` to see the output:
```bash
nix-build ./02-derivations/sandbox-test.nix -L
```

Observe: no network, no host filesystem, limited environment variables. This is how
Nix ensures builds are pure.

> **macOS note**: The sandbox on macOS is less strict than on Linux. Some things that
> would fail on Linux might "work" on macOS. Don't rely on this.

---

## When Things Go Wrong

### Build failures

```bash
# Build with verbose logs
nix-build ./02-derivations/hello.nix -L

# Keep the build directory on failure so you can inspect it
nix-build ./02-derivations/hello.nix --keep-failed
# Look for: /tmp/nix-build-*.drv-0/

# Get an interactive shell in the build environment (to debug)
nix-shell ./02-derivations/hello.nix
# Now you're in a shell with the same env vars as the build.
# You can run the build commands manually.
```

### Common failures

- `error: file 'nixpkgs' was not found` -- you don't have a channel set. Use
  `nix-channel --add https://nixos.org/channels/nixpkgs-unstable nixpkgs && nix-channel --update`
  or (better) switch to flakes in the next exercise.
- Build fails with `permission denied` -- sandbox issue, usually trying to write outside `$out`
- `hash mismatch` -- you changed inputs but Nix has a cached derivation with the old hash.
  Try `nix-collect-garbage` or use `--rebuild`.

---

## Key Takeaways

After this exercise you should understand:
- Derivations are build plans, not builds
- Eval phase (pure, produces `.drv`) vs build phase (sandboxed, produces store paths)
- `/nix/store/<hash>-<name>` and why the hash matters
- What a closure is and why it enables small Docker images and sound caching
- `stdenv.mkDerivation` and the phase system
- How to inspect the store: `nix-store -q --tree`, `nix path-info --closure-size`
- How to debug build failures: `-L`, `--keep-failed`, `nix-shell`

---

## Further Reading

- [Nix Pills #6-8](https://nixos.org/guides/nix-pills/our-first-derivation.html) -- derivations from scratch
- [nix.dev: Derivations](https://nix.dev/tutorials/packaging-existing-software) -- packaging tutorial
- [Nixpkgs Manual: stdenv](https://nixos.org/manual/nixpkgs/stable/#chap-stdenv) -- build phases reference
