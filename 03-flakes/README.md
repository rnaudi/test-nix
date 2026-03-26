# 03 -- Flakes

## Goal

Understand flakes -- Nix's module/package system. After this you'll use `flake.nix`
for everything and stop using `<nixpkgs>` / `nix-build` / `nix-shell` (the old CLI).

## Key Concepts

### What problem do flakes solve?

Before flakes:
- `import <nixpkgs> {}` uses whatever nixpkgs channel is configured on your system.
  Different machine = different nixpkgs = different builds. Not reproducible.
- No standard way to declare dependencies between Nix projects.
- No lockfile. No standard project structure.

Flakes fix this:
- `flake.nix` declares inputs (dependencies) and outputs (what you provide)
- `flake.lock` pins every input to an exact revision (like `go.sum` or `Cargo.lock`)
- Hermetic evaluation: flakes cannot access anything outside their declared inputs

### Flake anatomy

```nix
{
  description = "My project";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages.default = pkgs.hello;
        devShells.default = pkgs.mkShell { packages = [ pkgs.go ]; };
      }
    );
}
```

- **inputs**: other flakes this one depends on. Pinned in `flake.lock`.
- **outputs**: a function from inputs to an attrset of things this flake provides.
- **the `system` problem**: outputs are per-system (`x86_64-linux`, `aarch64-darwin`, etc.).
  `flake-utils.lib.eachDefaultSystem` is boilerplate that iterates over common systems.

### Standard output attributes

Flakes have conventional output names:

| Output | Purpose |
|--------|---------|
| `packages.${system}.default` | The main package. `nix build` builds this. |
| `packages.${system}.foo` | Named packages. `nix build .#foo` |
| `devShells.${system}.default` | Dev environment. `nix develop` enters this. |
| `checks.${system}.foo` | Tests/checks. `nix flake check` runs these. |
| `overlays.default` | An overlay to extend nixpkgs. |
| `apps.${system}.default` | Runnable application. `nix run` executes this. |

### flake.lock

After `nix flake lock` or the first `nix build`, Nix creates `flake.lock`. This pins:
- The exact git revision of every input
- The narHash (content hash) of the input tree
- Transitive inputs (inputs of inputs)

This means: clone your repo on any machine, run `nix build`, get the SAME result.
No "but I have a different nixpkgs channel" problems.

---

## Exercises

### Exercise 1: Create your first flake

```bash
cd 03-flakes
nix flake init
```

This creates a basic `flake.nix`. Look at it, then replace it with:

```nix
{
  description = "Flake exercise";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  };

  outputs = { self, nixpkgs }:
    let
      system = "aarch64-darwin";  # change to your system
      pkgs = nixpkgs.legacyPackages.${system};
    in {
      packages.${system}.default = pkgs.hello;
      packages.${system}.cowsay = pkgs.cowsay;
    };
}
```

Now explore:
```bash
nix flake show            # see what the flake exposes
nix flake metadata        # see inputs and their revisions
nix build .               # build the default package (hello)
./result/bin/hello
nix build .#cowsay        # build a named package
./result/bin/cowsay "Nix!"

cat flake.lock            # inspect the lockfile -- note the exact nixpkgs revision
```

### Exercise 2: The system problem and flake-utils

The previous flake hardcoded `aarch64-darwin`. That breaks on Linux.
This is the "system problem" -- every flake output is per-architecture.

Rewrite using `flake-utils`:

```nix
{
  description = "Flake exercise with flake-utils";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages.default = pkgs.hello;
        packages.cowsay = pkgs.cowsay;
      }
    );
}
```

```bash
nix flake show    # now shows outputs for multiple systems
nix build .       # still builds for your current system
```

Check `flake.lock` -- it now pins both nixpkgs AND flake-utils.

### Exercise 3: Update and pin inputs

```bash
# See current input revisions
nix flake metadata

# Update all inputs to latest
nix flake update
cat flake.lock   # revision changed

# Update only nixpkgs
nix flake update nixpkgs

# Pin nixpkgs to a specific revision (useful for security/stability)
# Replace the URL in flake.nix:
#   nixpkgs.url = "github:NixOS/nixpkgs/abc123def456...";
# Then: nix flake lock
```

### Exercise 4: Overlays -- extending nixpkgs

Create a new flake that adds a custom package to nixpkgs using an overlay:

```nix
{
  description = "Overlay exercise";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        # An overlay is a function: final -> prev -> { new-or-modified-packages }
        myOverlay = final: prev: {
          hello-custom = prev.stdenv.mkDerivation {
            pname = "hello-custom";
            version = "0.1.0";
            src = ./src;
            buildPhase = ''
              $CC -o hello hello.c
            '';
            installPhase = ''
              mkdir -p $out/bin
              cp hello $out/bin/
            '';
          };
        };

        pkgs = import nixpkgs {
          inherit system;
          overlays = [ myOverlay ];
        };
      in {
        packages.default = pkgs.hello-custom;
      }
    );
}
```

Create `03-flakes/src/hello.c`:
```c
#include <stdio.h>
int main() { printf("Hello from an overlay!\n"); return 0; }
```

```bash
nix build .
./result/bin/hello
```

### Exercise 5: Flake composition -- one flake as input to another

Create a subdirectory `03-flakes/consumer/flake.nix` that uses the parent flake as an input:

```nix
{
  description = "A flake that consumes another flake";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    # Reference a local flake (in practice this would be a git URL)
    my-flake.url = "path:../";
  };

  outputs = { self, nixpkgs, my-flake }:
    let
      system = "aarch64-darwin";  # adjust
      pkgs = nixpkgs.legacyPackages.${system};
    in {
      # Use a package from another flake
      packages.${system}.default = my-flake.packages.${system}.default;
    };
}
```

```bash
cd consumer
nix build .
./result/bin/hello
```

This is how flake composition works in practice: your infrastructure flake
can depend on your application flakes, your CI flake can depend on all of them, etc.

---

## When Things Go Wrong

- `error: getting status of '/nix/store/.../flake.nix': No such file or directory` --
  flake files must be tracked by git. Run `git init && git add flake.nix` in the directory.
  **This is the #1 flake gotcha.**

- `error: input 'nixpkgs' has unsupported input type` -- check the URL format.
  It should be `github:NixOS/nixpkgs/nixos-unstable`, not an HTTPS URL.

- `warning: Git tree '/path' is dirty` -- you have uncommitted changes. Nix evaluates
  the committed tree by default. Use `git add .` or `--impure` (avoid `--impure` in general).

- Eval is slow -- flake eval can take a while the first time as it fetches inputs.
  Subsequent runs use the lock and are fast.

---

## Key Takeaways

- `flake.nix` = inputs (deps) + outputs (what you provide)
- `flake.lock` = exact revision pinning of the entire input graph
- The system problem: outputs are per-architecture, `flake-utils` is boilerplate to handle it
- Overlays: `final -> prev -> { additions }` pattern to extend nixpkgs
- Flake composition: one flake as an input to another
- **Files must be git-tracked** for flakes to see them

---

## Further Reading

- [nix.dev: Flakes](https://nix.dev/concepts/flakes)
- [Zero to Nix: Flakes](https://zero-to-nix.com/concepts/flakes)
- [Flake schema reference](https://nix.dev/manual/nix/latest/command-ref/new-cli/nix3-flake)
