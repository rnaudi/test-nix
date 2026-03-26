# 07 -- Binary Caching & CI/CD

## Goal

Understand Nix's binary caching model and use it in CI/CD pipelines.
This is where the content-addressed store pays off at scale.

## The Old Way

Traditional CI caching:
- Cache `node_modules/` by hashing `package-lock.json` -- but a single dep update invalidates everything
- Cache Docker layers -- but changing an early layer rebuilds everything below
- Cache Go module downloads -- doesn't cache the compilation
- Every cache is a heuristic: "if this key matches, reuse this blob." Keys are fragile.
  Change the OS, the runner, the cache version string -- cache miss, full rebuild.

## The Nix Way

Nix caching is **sound** because it's content-addressed:
- Every derivation output has a hash computed from ALL its inputs
- Before building, Nix asks: "does `/nix/store/<hash>-<name>` exist in any configured cache?"
- If yes: download the pre-built result. No building.
- If no: build it, then optionally push the result to a cache for others.

This means:
- Partial cache hits work. Changed one package out of 50? Only that one rebuilds.
- Caching is cross-machine. Build on your laptop, CI gets the same store path from cache.
- No cache key fragility. The hash IS the key, and it's computed from the actual inputs.

### How substituters work

Nix calls caches "substituters." Before building any derivation, Nix:
1. Computes the output hash from inputs
2. Queries each substituter: "do you have this hash?"
3. If any says yes: download the narball (Nix archive), verify the hash, done
4. If none: build locally, then optionally `nix copy` to a substituter

Default substituter: `cache.nixos.org` (the official Nix binary cache).
You can add your own: Cachix, S3, or any HTTP server.

---

## Exercises

### Exercise 1: Understand local caching

Build something, then observe that rebuilding is instant:

```bash
cd 07-caching-and-ci

# Create a simple flake
cat > flake.nix << 'EOF'
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  inputs.flake-utils.url = "github:numtide/flake-utils";

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let pkgs = nixpkgs.legacyPackages.${system};
      in {
        packages.default = pkgs.hello;
        packages.cowsay = pkgs.cowsay;
      }
    );
}
EOF

git init && git add .

# Build (first time -- fetches from cache.nixos.org or builds)
time nix build .

# Build again (instant -- already in local store)
time nix build .

# Build a different package
time nix build .#cowsay

# Check what's in your store
nix path-info .
nix path-info .#cowsay
```

### Exercise 2: Inspect the binary cache

See where Nix is fetching pre-built packages from:

```bash
# Show substituters
nix show-config | grep substituters

# Check if a package exists in the official cache
nix path-info --store https://cache.nixos.org .#default

# Show the narinfo (metadata about a cached derivation)
STORE_PATH=$(nix build .#default --print-out-paths)
HASH=$(basename $STORE_PATH | cut -d'-' -f1)
curl "https://cache.nixos.org/${HASH}.narinfo" 2>/dev/null
```

### Exercise 3: Set up Cachix

[Cachix](https://www.cachix.org/) is a hosted binary cache for Nix.
Free tier available for open source.

```bash
# Install cachix
nix profile install nixpkgs#cachix

# Create an account at https://app.cachix.org
# Create a binary cache (e.g., "my-learning-cache")
cachix authtoken <your-token>

# Build something and push to your cache
nix build .
cachix push my-learning-cache ./result

# Now any machine with your cache configured can pull it
# Add to ~/.config/nix/nix.conf:
#   extra-substituters = https://my-learning-cache.cachix.org
#   extra-trusted-public-keys = my-learning-cache.cachix.org-1:xxxx=
```

### Exercise 4: `nix copy` -- manual cache operations

Before using Cachix, understand the underlying primitive:

```bash
# Copy a store path to a local directory (acts as a binary cache)
mkdir -p /tmp/my-nix-cache
nix copy --to file:///tmp/my-nix-cache .#default

# See what's in the cache
ls /tmp/my-nix-cache/

# Nuke the store path locally (careful -- only do this for the exercise)
# nix store delete $(nix build .#default --print-out-paths)

# Rebuild -- it should fetch from your local cache if configured
# nix build . --substituters file:///tmp/my-nix-cache --no-require-sigs
```

### Exercise 5: Tests as cached derivations

This is where caching gets powerful. If you express tests as Nix derivations,
unchanged tests don't re-run -- they're a cache hit.

Create `07-caching-and-ci/flake.nix` (replace the simple one):

```nix
{
  description = "Caching and CI exercise";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};

        myApp = pkgs.writeShellScriptBin "myapp" ''
          echo "Hello from myapp"
        '';

        # A test expressed as a derivation
        # If inputs don't change, this derivation is cached -- the test doesn't re-run
        myAppTests = pkgs.runCommand "myapp-tests" {
          buildInputs = [ myApp ];
        } ''
          # Run the app and check output
          output=$(myapp)
          expected="Hello from myapp"
          if [ "$output" = "$expected" ]; then
            echo "PASS: output matches"
            mkdir -p $out
            echo "passed" > $out/result
          else
            echo "FAIL: expected '$expected', got '$output'"
            exit 1
          fi
        '';

      in {
        packages.default = myApp;

        checks = {
          tests = myAppTests;
        };
      }
    );
}
```

```bash
git add flake.nix

# Run checks (builds the test derivation)
time nix flake check -L

# Run again -- instant, because nothing changed
time nix flake check

# Change the app (edit the echo string), run checks again -- test re-runs
```

The second `nix flake check` is instant because the test derivation's inputs
haven't changed, so the output is already in the store.

### Exercise 6: GitHub Actions CI pipeline

Create `07-caching-and-ci/.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: cachix/install-nix-action@v24
        with:
          extra_nix_config: |
            experimental-features = nix-command flakes

      # Optional: use Cachix for caching
      # - uses: cachix/cachix-action@v13
      #   with:
      #     name: my-learning-cache
      #     authToken: '${{ secrets.CACHIX_AUTH_TOKEN }}'

      - name: Check flake
        run: nix flake check -L

      - name: Build
        run: nix build -L

      - name: Build Docker image
        run: nix build .#docker -L
```

Key points:
- `cachix/install-nix-action` installs Nix on the CI runner
- `cachix/cachix-action` configures your binary cache (push after build, pull before)
- First CI run: slow (builds everything). Second run: fast (Cachix cache hits).
- `nix flake check` runs all `checks.*` derivations

---

## When Things Go Wrong

- **Cachix push fails with auth error**: check your auth token and cache name
- **CI is slow even with caching**: first run always builds. Check that Cachix is configured
  correctly (push + pull). Look for "copying path" in the logs.
- **Hash mismatch on cache pull**: the cache has a different build than expected.
  This usually means inputs changed. Check `flake.lock`.
- **"not a valid store path"**: you're trying to copy something that wasn't built.
  Build first, then copy.
- **macOS builds not cached for Linux CI**: builds are per-system. macOS store paths
  don't help Linux runners. Build on Linux to populate the cache for Linux CI.

---

## Key Takeaways

- Nix caching is content-addressed: the hash IS the cache key. No fragile key strategies.
- Partial cache hits: changed 1 of 50 packages? Only 1 rebuilds.
- Tests as derivations: unchanged tests = cache hit = instant "pass"
- Cachix: hosted binary cache. Build once, share with the team and CI.
- `nix flake check` runs all `checks.*` outputs -- ideal for CI
- First CI run is slow (cold cache). Subsequent runs are fast (warm cache).

---

## Further Reading

- [Cachix docs](https://docs.cachix.org/)
- [cachix/install-nix-action](https://github.com/cachix/install-nix-action)
- [cachix/cachix-action](https://github.com/cachix/cachix-action)
- [nix.dev: CI/CD](https://nix.dev/tutorials/nixos/continuous-integration-github-actions)
- [Binary cache specification](https://nix.dev/manual/nix/latest/store/types/http-binary-cache-store)
