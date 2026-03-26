# 04 -- DevShells & direnv

## Goal

Create reproducible, per-project development environments. Replace the
"install these 12 tools globally and hope the versions match" workflow.

## The Old Way

```markdown
## Development Setup
1. Install Node.js 20 (use nvm)
2. Install Python 3.11 (use pyenv)
3. Install Go 1.22 (use goenv or brew)
4. Install PostgreSQL client (brew install libpq)
5. Install jq, yq, curl (brew)
6. Set GOPATH to ...
7. Set DATABASE_URL to ...
```

6 months later, the README is wrong, a new hire spends a day setting up, and nobody
has the same versions of anything.

## The Nix Way

One `flake.nix`. Run `nix develop`. Done.

Everyone gets identical tools from `/nix/store`, pinned by `flake.lock`.
No global installs. No version managers. No conflicts between projects.

---

## Exercises

### Exercise 1: A polyglot devShell

Initialize the directory and create the flake:

```bash
cd 04-devshell
git init
```

Create `04-devshell/flake.nix`:

```nix
{
  description = "Polyglot dev environment";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in {
        devShells.default = pkgs.mkShell {
          packages = with pkgs; [
            # Languages
            nodejs_20
            python311
            go_1_22

            # Tools
            jq
            yq-go
            curl
            postgresql  # for psql client

            # Dev tools
            nixpkgs-fmt  # nix formatter
          ];

          # Environment variables
          env = {
            DATABASE_URL = "postgres://localhost:5432/mydb";
            GOPATH = "/tmp/gopath";
          };

          # Runs when you enter the shell
          shellHook = ''
            echo "--- dev environment ---"
            echo "node:   $(node --version)"
            echo "python: $(python3 --version)"
            echo "go:     $(go version)"
            echo "jq:     $(jq --version)"
            echo "psql:   $(psql --version)"
            echo "-----------------------"
          '';
        };
      }
    );
}
```

```bash
git add flake.nix
nix develop
```

Inside the shell, verify:
```bash
which node      # should point to /nix/store/...
which python3   # should point to /nix/store/...
which go        # should point to /nix/store/...
echo $DATABASE_URL
```

Exit the shell (`exit` or Ctrl-D). Those tools are gone from your PATH.
Your system is untouched.

### Exercise 2: Multiple named devShells

You might want different shells for different tasks (dev, CI, minimal):

```nix
devShells = {
  default = pkgs.mkShell {
    packages = with pkgs; [ nodejs_20 python311 go_1_22 jq postgresql ];
    shellHook = ''echo "Full dev shell"'';
  };

  ci = pkgs.mkShell {
    packages = with pkgs; [ nodejs_20 go_1_22 ];
    shellHook = ''echo "CI shell (minimal)"'';
  };

  python-only = pkgs.mkShell {
    packages = with pkgs; [ python311 python311Packages.pip python311Packages.black ];
    shellHook = ''echo "Python-only shell"'';
  };
};
```

```bash
nix develop          # enters default
nix develop .#ci     # enters ci
nix develop .#python-only
```

### Exercise 3: direnv integration

`nix develop` is explicit. `direnv` makes it automatic -- enter the directory,
get the shell. Leave the directory, lose the shell.

Install direnv if you don't have it:
```bash
nix profile install nixpkgs#direnv nixpkgs#nix-direnv
```

Add to your `~/.zshrc` or `~/.bashrc`:
```bash
eval "$(direnv hook zsh)"   # or bash
```

Create `04-devshell/.envrc`:
```
use flake
```

```bash
cd 04-devshell
direnv allow
# Tools are now in your PATH automatically
node --version
# cd out
cd ..
# Tools are gone
node --version  # fails or uses system node
```

### Exercise 4: packages vs nativeBuildInputs vs buildInputs

`mkShell` inherits from `mkDerivation`, so it has the same attributes.
Understanding the difference matters:

```nix
pkgs.mkShell {
  # packages: tools available in the shell (the simple way)
  packages = [ pkgs.jq pkgs.curl ];

  # nativeBuildInputs: tools needed at BUILD time (compilers, code generators)
  # These are for the build machine's architecture
  nativeBuildInputs = [ pkgs.pkg-config pkgs.cmake ];

  # buildInputs: libraries needed at build time (linked against)
  # These are for the TARGET architecture (matters for cross-compilation)
  buildInputs = [ pkgs.openssl pkgs.zlib ];
}
```

For devShells, `packages` is usually sufficient. The distinction between
`nativeBuildInputs` and `buildInputs` matters more when cross-compiling.

---

## When Things Go Wrong

- `error: getting status of '/path/flake.nix': No such file or directory` --
  flake files must be git-tracked. `git init && git add flake.nix`

- `direnv: error .envrc is blocked` -- run `direnv allow`

- `nix develop` is slow the first time -- it's fetching and building all the packages.
  Subsequent runs are fast (cached in the store). This is normal.

- A package doesn't exist -- use `nix search nixpkgs#<name>` to find the right attribute name.

- Version you need isn't in nixpkgs -- check [search.nixos.org](https://search.nixos.org/packages)
  or use a specific nixpkgs revision that has it.

---

## Key Takeaways

- `devShells` replace global tool installation and version managers
- `nix develop` gives you a shell with exact, pinned tool versions
- `direnv` + `use flake` = automatic per-directory environments
- Your system is never modified. Tools exist only in `/nix/store/`
- Onboarding becomes: `git clone` + `nix develop` (or just `cd` with direnv)

---

## Further Reading

- [nix.dev: Dev environments](https://nix.dev/tutorials/first-steps/dev-environment)
- [direnv wiki: Nix](https://github.com/direnv/direnv/wiki/Nix)
- [nix-direnv](https://github.com/nix-community/nix-direnv) -- cached direnv for Nix
