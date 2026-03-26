# 08 -- Distributed Builds & Build Farms

## Goal

Offload builds to remote machines, fan out work across a build farm,
and understand how Nix's DAG-awareness enables distributed builds that
traditional CI can't do cleanly.

## Why This Matters

Your laptop is slow. CI runners are weak (2-4 cores, limited RAM).
Nix knows the full dependency DAG before building anything. This means:

1. **Remote builders**: Your laptop evaluates the flake, sends `.drv` files to a beefy server,
   the server builds, sends results back. Your laptop never compiles anything.

2. **Parallel fan-out**: Independent derivations can build on different machines simultaneously.
   Nix handles the scheduling.

3. **Cross-platform builds**: macOS can't build Linux derivations natively. But your macOS
   laptop can delegate to a Linux builder. This is how you build Linux Docker images from a Mac.

4. **Test parallelism**: In a monorepo with many packages, each package's tests are independent
   derivations. They can run on different machines in parallel, and each is individually cached.

---

## Key Concepts

### Remote builders

Nix can delegate builds over SSH:

```
Your laptop                         Build server
  nix build .                        (big machine, Linux)
    |                                    |
    |-- evaluate flake.nix               |
    |-- produce .drv files               |
    |-- send .drv + inputs via SSH ----->|
    |                                    |-- build in sandbox
    |                                    |-- store result
    |<---- send result back via SSH -----|
    |-- store in local /nix/store
```

Configuration in `/etc/nix/machines` or `nix.conf`:

```
# /etc/nix/machines
ssh://builder@build-server x86_64-linux /path/to/ssh-key 4 2 big-parallel,kvm
#     ^                    ^             ^                ^ ^ ^
#     SSH URI              system        key              | | features
#                                                        | speed factor
#                                                        max jobs
```

Or via `nix.conf`:
```
builders = ssh://builder@build-server x86_64-linux
builders-use-substitutes = true  # let the builder use caches too
```

### Linux builders from macOS

This is the most common use case. You need Linux builds (for Docker images, CI,
deployment) but you develop on macOS. Options:

1. **Docker-based Linux builder**: Run a NixOS container in Docker Desktop as a remote builder
2. **Linux VM**: UTM, Parallels, or OrbStack running NixOS
3. **Cloud instance**: EC2, Hetzner, etc. with Nix installed
4. **`linux-builder` from nix-darwin**: If using nix-darwin, it can manage a Linux VM for you

### Hydra and Nix-native CI

Traditional CI (GitHub Actions, Jenkins) doesn't understand Nix's dependency graph.
It runs steps sequentially, builds everything, and cache logic is external.

Nix-native CI systems understand derivations:

| System | How it works |
|--------|-------------|
| **Hydra** | The original Nix CI. Evaluates flakes, builds all outputs, caches to a binary cache. Open source, complex to operate. |
| **Hercules CI** | Commercial Nix CI. Evaluates your flake, builds only what changed, pushes to cache. Agent-based. |
| **Garnix** | Simple Nix CI. Connect GitHub, it builds your flake. Free for open source. |
| **FlakeHub** | Not CI per se, but a flake registry. Publish flake outputs, version them, share across projects. |

These systems:
- Evaluate the flake to discover all derivations
- Check which outputs are already cached
- Build only what's missing, in parallel, distributed across workers
- Push results to a binary cache

---

## Exercises

### Exercise 1: Understand build delegation (locally)

Before setting up remote builders, understand what Nix does during a build:

```bash
cd 08-distributed-builds

cat > flake.nix << 'EOF'
{
  inputs.nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
  inputs.flake-utils.url = "github:numtide/flake-utils";

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};

        # Three independent packages -- could build in parallel
        toolA = pkgs.writeShellScriptBin "tool-a" ''echo "tool A"'';
        toolB = pkgs.writeShellScriptBin "tool-b" ''echo "tool B"'';
        toolC = pkgs.writeShellScriptBin "tool-c" ''echo "tool C"'';

        # A package that depends on all three
        combined = pkgs.symlinkJoin {
          name = "all-tools";
          paths = [ toolA toolB toolC ];
        };
      in {
        packages = {
          tool-a = toolA;
          tool-b = toolB;
          tool-c = toolC;
          default = combined;
        };

        checks = {
          test-a = pkgs.runCommand "test-a" { buildInputs = [ toolA ]; } ''
            tool-a | grep "tool A" && mkdir -p $out && echo pass > $out/result
          '';
          test-b = pkgs.runCommand "test-b" { buildInputs = [ toolB ]; } ''
            tool-b | grep "tool B" && mkdir -p $out && echo pass > $out/result
          '';
          test-c = pkgs.runCommand "test-c" { buildInputs = [ toolC ]; } ''
            tool-c | grep "tool C" && mkdir -p $out && echo pass > $out/result
          '';
        };
      }
    );
}
EOF

git init && git add .

# Show the derivation graph
nix derivation show .#default --recursive | head -50

# Build with max parallelism
nix build . -L --max-jobs auto

# Run all checks (independent -- Nix builds them in parallel)
nix flake check -L
```

### Exercise 2: Set up a Docker-based Linux builder (macOS)

This lets your Mac build Linux derivations by delegating to a NixOS Docker container.

```bash
# Run a NixOS Docker container as a builder
docker run -d \
  --name nix-builder \
  --restart unless-stopped \
  -p 2222:22 \
  nixos/nix:latest \
  sh -c "nix-daemon"
```

**Note**: This is a simplified example. A production setup would use
`nix-darwin`'s `linux-builder` module or a dedicated VM. The key concept is:
Nix sends `.drv` files over SSH, the remote builds, and sends results back.

For a real setup, consider:
- [OrbStack](https://orbstack.dev/) -- runs a NixOS Linux VM with near-native performance on macOS
- [nix-darwin linux-builder](https://nixos.org/manual/nix/stable/advanced-topics/distributed-builds)

### Exercise 3: Explore nix build --builders

Even without a real remote builder, understand the flag:

```bash
# See current builder config
nix show-config | grep builders

# The format for specifying builders
# nix build . --builders 'ssh://user@host x86_64-linux /path/to/key 4 2'
#                         ^                ^             ^            ^ ^
#                         SSH URI          system         SSH key     | speed factor
#                                                                    max parallel jobs

# builders-use-substitutes lets the remote builder pull from caches
# instead of your machine uploading everything
nix show-config | grep builders-use-substitutes
```

### Exercise 4: Test caching at monorepo scale

Simulate a monorepo where each package has independent tests:

```nix
# Already done in Exercise 1 above.
# The key insight: run nix flake check twice.

# First run: builds all test derivations
time nix flake check -L

# Change only tool-a
# Edit the echo string in toolA

# Second run: only test-a re-runs. test-b and test-c are cached.
time nix flake check -L
```

Watch the output carefully on the second run. You'll see that unchanged tests
produce "substituted" or are instant -- they're not re-executed.

This scales: in a monorepo with 100 packages, changing one package only
re-tests that package and its dependents. Everything else is a cache hit.

### Exercise 5: Explore Garnix (Nix-native CI)

If you push your flake to GitHub, [Garnix](https://garnix.io/) will build it:

1. Go to https://garnix.io/ and sign in with GitHub
2. Enable it for your repo
3. Push a commit
4. Garnix evaluates your flake, discovers all `packages.*` and `checks.*`
5. Builds only what's not cached
6. Reports results as GitHub check statuses

Compare this to the GitHub Actions workflow from exercise 07:
- GitHub Actions: you write the workflow, manage caching, define build steps
- Garnix: it reads your `flake.nix` and figures out what to build

---

## Architecture: How It All Fits Together

```
Developer laptop (macOS)
  |
  |-- nix develop              (devShell -- local)
  |-- nix build .              (builds locally or delegates to remote builder)
  |-- nix build .#docker       (needs Linux builder for Linux images)
  |
  v
Binary cache (Cachix / S3)
  |
  |-- receives built derivations from laptop/CI
  |-- serves cached derivations to CI/other developers
  |
  v
CI (GitHub Actions + Nix / Garnix / Hercules CI)
  |
  |-- nix flake check          (runs tests as derivations)
  |-- nix build .#docker       (builds Docker image)
  |-- docker push / deploy     (ship it)
  |
  |-- Cache hit? Skip the build. Cache miss? Build and push to cache.
```

The feedback loop:
1. Developer builds locally -> pushes to cache
2. CI pulls from cache -> only builds what's new -> pushes results to cache
3. Other developers pull from cache -> instant builds
4. Deployment pulls from cache -> exact same artifacts as CI tested

---

## Tradeoffs (honest)

### Where distributed Nix builds shine
- Monorepos with many packages: DAG-aware caching and parallelism
- Cross-platform: macOS -> Linux delegation
- Teams: one person's build warms the cache for everyone
- CI: sound caching eliminates redundant builds

### Where it's painful
- **Operational complexity**: setting up remote builders, SSH keys, Nix daemon permissions
- **Eval time**: large flakes take seconds-to-minutes just to evaluate before building starts
- **Learning curve**: the team needs to understand Nix, not just you
- **macOS Nix issues**: sandbox limitations, fewer cached packages than Linux, slower builds
- **Hydra is hard to operate**: the original Nix CI is powerful but operationally heavy
- **Store size**: `/nix/store` grows fast. GC is manual. On CI runners, this requires management.

---

## Key Takeaways

- Nix knows the full build DAG before building -> can distribute and parallelize intelligently
- Remote builders: evaluate locally, build remotely over SSH
- Linux builders from macOS: essential for Docker images and Linux deployments
- Test-as-derivation caching: unchanged tests don't re-run, even across machines
- Nix-native CI (Garnix, Hercules CI) understands flakes natively and only builds what changed
- The full workflow: develop -> cache -> CI -> cache -> deploy, with sound caching at every step

---

## Further Reading

- [Nix Manual: Distributed builds](https://nix.dev/manual/nix/latest/advanced-topics/distributed-builds)
- [Hydra](https://nixos.org/hydra/) -- the original Nix CI
- [Hercules CI](https://hercules-ci.com/) -- commercial Nix CI
- [Garnix](https://garnix.io/) -- simple Nix CI
- [FlakeHub](https://flakehub.com/) -- flake publishing and discovery
- [Blog: Nix at scale](https://discourse.nixos.org/t/nix-at-scale/18842) -- community experiences
