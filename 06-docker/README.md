# 06 -- Docker Images with Nix

## Goal

Build minimal, reproducible OCI images using Nix's `dockerTools`.
No Dockerfile. No Docker daemon needed for building. Images contain
only the runtime closure -- nothing else.

## The Old Way

```dockerfile
# Multi-stage Dockerfile for a Go binary
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /app/server

FROM alpine:3.19
RUN apk add --no-cache ca-certificates
COPY --from=builder /app/server /usr/local/bin/
CMD ["server"]
```

Problems:
- alpine:3.19 includes a shell, package manager, busybox, etc. (~5-7MB of stuff you don't need)
- Non-deterministic: `apk add` fetches whatever is latest. Build today != build tomorrow.
- Docker layer caching is fragile (change one early layer, rebuild everything below it)
- The builder stage leaks info: build-time secrets, intermediate files, layer history

## The Nix Way

```nix
dockerTools.buildLayeredImage {
  name = "my-server";
  tag = "latest";
  contents = [ myPackage ];
  config.Cmd = [ "${myPackage}/bin/server" ];
}
```

What you get:
- Image contains ONLY `myPackage` and its runtime dependencies (the Nix closure)
- No shell, no package manager, no OS. Just your binary and its deps.
- Each Nix store path becomes a Docker layer -- maximizes layer reuse
- Bit-for-bit reproducible: same inputs = same image hash
- No Docker daemon needed to build

---

## Key Concepts

### Nix closures -> Docker layers

When Nix builds a Docker image, it takes the **closure** of your package
(the package + all its runtime dependencies), and turns each store path
into a Docker layer. This means:

- Common dependencies (glibc, openssl) are shared across images as layers
- Updating your app only changes the top layer
- The image is exactly the size of the closure, nothing more

### dockerTools variants

| Function | Description |
|----------|-------------|
| `dockerTools.buildImage` | Simple, single-layer image. Good for basics. |
| `dockerTools.buildLayeredImage` | Multi-layer, each store path = layer. Best for production. |
| `dockerTools.streamLayeredImage` | Like buildLayeredImage but streams directly to `docker load`. Doesn't write a tarball to disk. |

### No shell inside the image

By default, Nix Docker images have no shell (`/bin/sh` doesn't exist).
This is a feature: smaller attack surface, no exec-into-container debugging.
If you need a shell for debugging, explicitly add `pkgs.bashInteractive` to `contents`.

---

## Exercises

### Exercise 1: Build a Docker image for a Go binary

Use the Go tool from exercise 05, or create a simple one.

Create `06-docker/server/main.go`:
```go
package main

import (
	"fmt"
	"net/http"
	"os"
)

func main() {
	port := os.Getenv("PORT")
	if port == "" {
		port = "8080"
	}

	http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		fmt.Fprintf(w, `{"status":"ok"}`)
	})

	fmt.Printf("Listening on :%s\n", port)
	http.ListenAndServe(":"+port, nil)
}
```

```bash
cd 06-docker/server
go mod init server
```

`06-docker/flake.nix`:
```nix
{
  description = "Docker image exercise";

  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};

        server = pkgs.buildGoModule {
          pname = "server";
          version = "0.1.0";
          src = ./server;
          vendorHash = null;
        };
      in {
        packages = {
          default = server;

          # Docker image using buildLayeredImage
          docker = pkgs.dockerTools.buildLayeredImage {
            name = "my-server";
            tag = "latest";

            contents = [ server ];

            config = {
              Cmd = [ "${server}/bin/server" ];
              Env = [ "PORT=8080" ];
              ExposedPorts = { "8080/tcp" = {}; };
            };
          };
        };
      }
    );
}
```

```bash
git init && git add .
nix build .#docker -L

# Load into Docker
docker load < result

# Run it
docker run --rm -p 8080:8080 my-server:latest

# Test
curl http://localhost:8080/health
```

### Exercise 2: Compare with a Dockerfile

Create `06-docker/Dockerfile`:
```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY server/ .
RUN go mod download
RUN CGO_ENABLED=0 go build -o /app/server

FROM alpine:3.19
COPY --from=builder /app/server /usr/local/bin/
CMD ["server"]
```

```bash
docker build -t server-dockerfile .
```

Now compare:
```bash
# Image sizes
docker images | grep -E "(my-server|server-dockerfile)"

# Layers
docker inspect my-server:latest | jq '.[0].RootFS.Layers | length'
docker inspect server-dockerfile:latest | jq '.[0].RootFS.Layers | length'

# What's actually in the Nix image?
docker run --rm my-server:latest ls /    # will fail -- no ls!
docker run --rm server-dockerfile:latest ls /   # works -- alpine has a shell
```

The Nix image: no shell, no ls, no package manager. Just the binary and its runtime deps.

### Exercise 3: Add a debug variant

Sometimes you need a shell for debugging. Create a variant:

```nix
packages.docker-debug = pkgs.dockerTools.buildLayeredImage {
  name = "my-server-debug";
  tag = "latest";

  contents = [
    server
    pkgs.bashInteractive
    pkgs.coreutils
    pkgs.curl
  ];

  config = {
    Cmd = [ "${server}/bin/server" ];
    Env = [ "PORT=8080" ];
  };
};
```

```bash
nix build .#docker-debug -L
docker load < result
docker run --rm -it my-server-debug:latest bash
# Now you can ls, curl, etc.
```

Compare the size difference between `docker` and `docker-debug`.

### Exercise 4: streamLayeredImage (no tarball on disk)

For large images, `streamLayeredImage` is more efficient -- it pipes directly to Docker:

```nix
packages.docker-stream = pkgs.dockerTools.streamLayeredImage {
  name = "my-server";
  tag = "stream";
  contents = [ server ];
  config.Cmd = [ "${server}/bin/server" ];
};
```

```bash
nix build .#docker-stream -L
# result is now a script, not a tarball
./result | docker load
```

### Exercise 5: Inspect closure sizes

Understand what's actually in your image:

```bash
# Closure size of the server binary
nix path-info --closure-size .#default

# Closure tree -- every runtime dependency
nix-store -q --tree $(nix build .#default --print-out-paths)

# What's the biggest dependency?
nix path-info --closure-size --human-readable .#default -r | sort -k2 -h
```

---

## When Things Go Wrong

- `docker load` fails: make sure Docker Desktop is running. Nix builds the image,
  Docker loads it.

- Image runs on macOS Docker but not Linux: if you're building on macOS, the image
  is for `aarch64-darwin` by default. For Linux containers (what Docker Desktop runs),
  you need to build for `x86_64-linux` or `aarch64-linux`. This requires a Linux builder
  (covered in exercise 08) or using `pkgsCross`.

- Image is larger than expected: check the closure. `nix path-info -r` shows every
  dependency. Sometimes a build-time dependency leaks into the runtime closure.

- `Cmd` not found: make sure the binary path uses `${package}/bin/name`. It must be
  an absolute Nix store path.

---

## Key Takeaways

- `dockerTools.buildLayeredImage` = Nix closure -> OCI image. Minimal, reproducible, no Dockerfile.
- No shell, no package manager by default = smaller attack surface
- Each store path = a Docker layer -> shared layers across images
- `streamLayeredImage` for large images (avoids writing tarball)
- Nix-built images are bit-for-bit reproducible. Same inputs = same image hash.
- Building Linux images from macOS requires a Linux builder (or cross-compilation)

---

## Further Reading

- [Nixpkgs Manual: dockerTools](https://nixos.org/manual/nixpkgs/stable/#sec-pkgs-dockerTools)
- [nix2container](https://github.com/nlewo/nix2container) -- faster alternative, OCI-native, better layer strategy
- [Nix Docker best practices (Determinate Systems)](https://determinate.systems/posts/nix-docker-images)
