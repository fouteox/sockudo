# Sockudo for large-page arm64 kernels

This branch of the fork holds no Sockudo code. Its only workflow,
[build-image.yml](.github/workflows/build-image.yml), builds the upstream
[sockudo/sockudo](https://github.com/sockudo/sockudo) releases as they are, for linux/arm64,
with `JEMALLOC_SYS_WITH_LG_PAGE=16`.

Upstream's arm64 image builds jemalloc for 4 KiB pages. On a kernel with larger pages, such as the
16 KiB pages of the Raspberry Pi 5, it exits at startup:

```
<jemalloc>: Unsupported system page size
```

With 2^16, jemalloc runs on 4, 16 and 64 KiB pages. rustc makes the same choice for its own
aarch64 jemalloc.

Images are published as `ghcr.io/fouteox/sockudo:<version>-lgpage16.<revision>`. Every image is
signed with cosign keyless and attested, both with its BuildKit SLSA provenance and with a GitHub
artifact attestation. The signing identity is the workflow on this branch.

The `master` branch mirrors upstream, and changes proposed to upstream start from it.
