# buildpack-deps

This repository contains Docker images that ship the latest common build tools
and libraries on legacy systems.
They are useful for building software that target a wide range of systems,
including legacy ones.

If you are targeting a specific Debian or Ubuntu release, consider
[gcc-ports](https://github.com/ZhongRuoyu/gcc-ports) or
[llvm-ports](https://github.com/ZhongRuoyu/llvm-ports).
Both projects offer Docker images tagged by toolchain version and distribution
codename.

## Images

The pre-built images are available on Docker Hub as
[`zhongruoyu/buildpack-deps`](https://hub.docker.com/r/zhongruoyu/buildpack-deps)
and on GitHub Container Registry as
[`ghcr.io/zhongruoyu/buildpack-deps`](https://ghcr.io/zhongruoyu/buildpack-deps).

The x86_64 images are based on the `centos:6` image, which provides glibc 2.12.
This version of glibc is compatible with most legacy systems that are still in
use today.

The AArch64 images are based on the `centos:7` image, which provides glibc 2.17.
This version of glibc is the first that supports AArch64.

Three tags are provided: `base`, `extended`, and `llvm`.

The `base`-tagged image contains the basic tools, including:

| Tool / Library  | Version    |
| --------------- | ---------- |
| CA certificates | 2026-12-03 |
| GCC             | 16.2.0     |
| GNU Make        | 4.4.1      |
| GNU Binutils    | 2.47       |

The `extended`-tagged image contains, in addition to the tools above:

| Tool / Library | Version |
| -------------- | ------- |
| zlib           | 1.4     |
| OpenSSL        | 4.1.1   |
| curl           | 8.24.0  |
| Git            | 2.98.0  |
| CMake          | 4.5.2   |
| Python         | 3.15.3  |

The `llvm`-tagged image contains, in addition to the tools above:

| Tool / Library | Version |
| -------------- | ------- |
| LLVM           | 23.1.8  |

## License

This project is [MIT-licensed](LICENSE).
