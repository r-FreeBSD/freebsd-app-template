---
name: freebsd-userspace
description: Build and maintain FreeBSD CLI tools, libraries, services, ports, and packages using native interfaces, appropriate languages, and verified install and runtime behavior.
---

# FreeBSD userspace and packaging

Follow [AGENTS.md](../../../AGENTS.md). Trace the affected commands, library callers, file formats, tests, build definitions, and package metadata. Confirm the target release and architecture and reuse the existing implementation language and build system when suitable.

- Choose C/C++ for existing native libraries or ABI integration, Rust for safe standalone tools, Python for suitable automation, and POSIX sh for small command sequences. Verify FreeBSD compiler/runtime/library support before choosing Zig, Objective-C, or another language. Objective-C requires a demonstrated runtime/framework such as the project's existing GNUstep setup; macOS frameworks are not implied by compiler support.
- Consult target-release manpages for descriptor ownership, short I/O, EINTR, nonblocking behavior, signal safety, child reaping, sockets, and event-loop behavior. Use kqueue when it fits the workload; retain a suitable existing portable event library. Do not replace Linux-specific APIs with guessed BSD equivalents.
- Distinguish base-system tools and libraries from ports under the configured prefix, commonly `/usr/local`. Check BSD make versus GNU make, BSD utility flags, shell assumptions, library discovery, and runtime linking. Use dependency discovery already supported by the build rather than hard-coded include/library paths.
- Preserve exit status and stdout contracts for command callers. Keep diagnostics on stderr; handle cancellation, broken pipes, timeouts, and partial output according to the command's interface. Validate IPC requests and use argument arrays for child processes.
- For services, integrate with `rc(8)`/`rc.subr(8)` and use `daemon(8)` only when appropriate. Specify identity, configuration, pid/log ownership, startup dependencies, stop behavior, and restart behavior. Do not enable a service or change host configuration as a side effect of a build.
- Use Capsicum or jails where their actual capability and lifecycle model fits; identify needed resources before entering capability mode. Validate helper requests independently of the GUI and keep privileges narrow.

For packaging, follow the [Porter's Handbook](https://docs.freebsd.org/en/books/porters-handbook/). Respect PREFIX/LOCALBASE and the project's staging/DESTDIR conventions. Declare build and runtime dependencies and licenses, preserve configuration and user data on upgrades, and avoid root-dependent compilation or host writes during staging. Use poudriere for clean port builds when available, and check package contents and shared-library dependencies.

Run the existing focused tests plus a regression for changed behavior. Verify native FreeBSD build and execution, then clean package install, ordinary-user launch, upgrade, and removal where packaging changed. A jail can validate userspace isolation and packaging but shares its host kernel; record the jail and host versions when relevant. Mark NetBSD and GhostBSD acceptance separately, even if source builds unchanged.
