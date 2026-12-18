# MAAP Base Image

Minimalist MAAP base image with conda/mamba package management.

## Binary Compatibility (glibc Requirement)

### Important for prebuilt binaries:

This image uses **glibc 2.36** (Debian 12). Binaries compiled in this image require glibc 2.36 or newer at runtime.

**Compatibility implications:**
- **Algorithms that compile at registration time** are fully compatible - build and run environments use the same image with matching glibc
- **Prebuilt binaries** must be compiled on a system with glibc 2.36 or compatible
- Binaries compiled in this image will NOT run on older systems (e.g., Debian 11 with glibc 2.31, Ubuntu 22.04 with glibc 2.35)
- Binaries compiled on older systems may fail to start in this image

### Version history:
- **v6.0.0 and earlier**: glibc 2.31 (Debian 11)
- **v6.2.0+**: glibc 2.36 (Debian 12) ← Breaking change for prebuilt binaries

### Why this matters:

When you compile a binary, it links against the system's glibc. That binary requires at least that glibc version to run. If you compile on a newer system (glibc 2.36) and try to run on an older system (glibc 2.31), you'll get errors like:
```
/lib/x86_64-linux-gnu/libc.so.6: version 'GLIBC_2.36' not found
```

**Best practice**: Compile binaries on the oldest system you need to support, or compile at algorithm registration time using this image.

