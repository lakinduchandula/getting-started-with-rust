# Shared dev container

The GitHub Actions workflow publishes the common tools image to:

```text
ghcr.io/lakinduchandula/getting-started-with-rust-devcontainer:latest
```

The image is based on the Dev Containers Debian base and adds Git LFS and `jq`.
This project adds Rust separately in `devcontainer.json`; other projects can
reuse the image and add their own language features:

```json
{
  "image": "ghcr.io/lakinduchandula/getting-started-with-rust-devcontainer:latest",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {}
  }
}
```

The workflow publishes on pushes to `main` that change the Dockerfile and
supports manual runs. After its first successful run, set the GHCR package
visibility to public to allow projects outside this repository to pull it
without authentication. Keep the package private if access should be restricted.
