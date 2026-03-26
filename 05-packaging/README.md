# 05 -- Packaging Go, Rust, and Node Projects

## Goal

Package real programs in three languages using Nix's language-specific builders.
Understand how each builder works, what it hashes, and where the hermetic boundary is.

## Key Concepts

### Language-specific builders

`stdenv.mkDerivation` works for anything but knows nothing about Go modules,
Cargo crates, or npm packages. Language-specific builders add that knowledge:

| Builder | Language | What it understands |
|---------|----------|-------------------|
| `buildGoModule` | Go | `go.sum`, module proxy, vendoring |
| `buildRustPackage` / `crane` | Rust | `Cargo.lock`, crate registry |
| `buildNpmPackage` | Node.js | `package-lock.json`, npm registry |

They all follow the same pattern:
1. Fetch dependencies in a **fixed-output derivation** (FOD) -- allowed to access network, but the output hash is pre-declared
2. Build in a **sandboxed derivation** -- no network, uses the fetched deps

The pre-declared hash (e.g., `vendorHash`, `cargoHash`, `npmDepsHash`) is how Nix
knows whether to re-fetch dependencies. Change your lockfile, hash changes, deps re-fetch.

### The hash workflow (annoying but important)

When you first package something, you don't know the hash. The workflow is:

1. Set the hash to `lib.fakeHash` (a placeholder)
2. Run `nix build` -- it will fail with "hash mismatch: expected X, got Y"
3. Copy the "got" hash into your Nix expression
4. Run `nix build` again -- now it works

This is annoying. It's intentional. It forces you to declare what you expect,
and Nix verifies it.

---

## Exercises

### Exercise 1: Package a Go CLI

Create a small Go project:

`05-packaging/go-tool/main.go`:
```go
package main

import (
	"encoding/json"
	"fmt"
	"os"
)

func main() {
	if len(os.Args) < 2 {
		fmt.Fprintln(os.Stderr, "usage: jsonfmt <json-string>")
		os.Exit(1)
	}

	var v interface{}
	if err := json.Unmarshal([]byte(os.Args[1]), &v); err != nil {
		fmt.Fprintf(os.Stderr, "invalid JSON: %v\n", err)
		os.Exit(1)
	}

	out, _ := json.MarshalIndent(v, "", "  ")
	fmt.Println(string(out))
}
```

```bash
cd 05-packaging/go-tool
go mod init jsonfmt
```

`05-packaging/go-tool/flake.nix`:
```nix
{
  description = "A simple Go JSON formatter";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages.default = pkgs.buildGoModule {
          pname = "jsonfmt";
          version = "0.1.0";
          src = ./.;

          # First time: use lib.fakeHash, build, get the real hash from the error
          vendorHash = null;  # null means "no dependencies" (pure stdlib)
        };
      }
    );
}
```

```bash
git init && git add .
nix build -L
./result/bin/jsonfmt '{"b":2,"a":1}'
```

Now add a dependency (e.g., `go get github.com/fatih/color`) and watch the `vendorHash`
workflow in action. Set `vendorHash = lib.fakeHash;`, build, copy the real hash.

### Exercise 2: Package a Rust CLI

`05-packaging/rust-tool/src/main.rs`:
```rust
use std::env;
use std::fs;
use sha2::{Sha256, Digest};

fn main() {
    let args: Vec<String> = env::args().collect();
    if args.len() < 2 {
        eprintln!("usage: filehash <path>");
        std::process::exit(1);
    }

    let contents = fs::read(&args[1]).expect("Failed to read file");
    let hash = Sha256::digest(&contents);
    println!("{}  {}", hex::encode(hash), &args[1]);
}
```

```bash
cd 05-packaging/rust-tool
cargo init --name filehash
cargo add sha2 hex
cargo build  # make sure it compiles
```

`05-packaging/rust-tool/flake.nix`:
```nix
{
  description = "A Rust file hasher";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages.default = pkgs.rustPlatform.buildRustPackage {
          pname = "filehash";
          version = "0.1.0";
          src = ./.;

          # Same workflow: lib.fakeHash first, then real hash
          cargoHash = pkgs.lib.fakeHash;
        };
      }
    );
}
```

```bash
git init && git add .
nix build -L  # will fail with hash mismatch -- copy the real hash
# Update cargoHash with the real value
nix build -L
./result/bin/filehash ./flake.nix
```

### Exercise 3: Package a Node.js CLI

`05-packaging/node-tool/index.js`:
```javascript
#!/usr/bin/env node
const http = require("http");
const url = require("url");

const server = http.createServer((req, res) => {
  const parsed = url.parse(req.url, true);
  if (parsed.pathname === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ status: "ok", timestamp: new Date().toISOString() }));
  } else {
    res.writeHead(404);
    res.end("Not found");
  }
});

const port = process.env.PORT || 3000;
server.listen(port, () => {
  console.log(`Listening on :${port}`);
});
```

```bash
cd 05-packaging/node-tool
npm init -y
# Set "bin": { "healthcheck-server": "./index.js" } in package.json
```

`05-packaging/node-tool/flake.nix`:
```nix
{
  description = "A Node.js health check server";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages.default = pkgs.buildNpmPackage {
          pname = "healthcheck-server";
          version = "0.1.0";
          src = ./.;

          # Same hash workflow
          npmDepsHash = pkgs.lib.fakeHash;

          # If no npm deps, this might just work with an empty hash
          dontNpmBuild = true;  # no build step needed for this simple project
        };
      }
    );
}
```

### Exercise 4: Multi-package flake

Create a top-level `05-packaging/flake.nix` that exposes all three tools as separate packages:

```nix
{
  description = "Multiple packages from one flake";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages = {
          jsonfmt = pkgs.callPackage ./go-tool/package.nix {};
          filehash = pkgs.callPackage ./rust-tool/package.nix {};
          healthcheck = pkgs.callPackage ./node-tool/package.nix {};
        };
      }
    );
}
```

You'd extract each package definition into a `package.nix` in its subdirectory.
This is the standard nixpkgs pattern: separate package definition from flake wiring.

---

## When Things Go Wrong

- **Hash mismatch**: Expected workflow. Copy the "got" hash from the error message.
- **`vendorHash` is wrong after adding a dependency**: You changed `go.sum`. Update `vendorHash`.
- **Rust build fails with missing system library**: Add it to `buildInputs`. E.g., `buildInputs = [ pkgs.openssl ];`
  and `nativeBuildInputs = [ pkgs.pkg-config ];`.
- **Node build tries to access network**: `buildNpmPackage` should handle this, but if you have
  postinstall scripts that fetch things, they'll fail in the sandbox.
- **`git add` missing files**: Flakes only see git-tracked files. `git add .` before building.

---

## Key Takeaways

- Language-specific builders handle dependency fetching and sandboxed building
- The hash workflow (fakeHash -> build -> copy real hash) is the standard way to set up FODs
- All three builders follow the same pattern: fetch deps (network allowed, hash verified) -> build (sandboxed)
- `callPackage` + separate `package.nix` files is the standard nixpkgs pattern for organizing packages
- Multi-package flakes expose multiple `packages.${system}.*` outputs

---

## Further Reading

- [Nixpkgs: buildGoModule](https://nixos.org/manual/nixpkgs/stable/#sec-language-go)
- [Nixpkgs: buildRustPackage](https://nixos.org/manual/nixpkgs/stable/#compiling-rust-applications-with-cargo)
- [Nixpkgs: buildNpmPackage](https://nixos.org/manual/nixpkgs/stable/#javascript-buildNpmPackage)
- [crane](https://crane.dev/) -- alternative Rust builder with better caching
