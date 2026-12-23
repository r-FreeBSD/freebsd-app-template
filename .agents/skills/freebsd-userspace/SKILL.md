---
name: freebsd-userspace
description: Build and maintain FreeBSD CLI tools, libraries, services, ports, and packages using native interfaces, appropriate languages, and verified install and runtime behavior.
---

# FreeBSD userspace and packaging

Follow [AGENTS.md](../../../AGENTS.md). Use this skill for userspace implementation, service integration, and packaging; use [freebsd-x11-desktop](../freebsd-x11-desktop/SKILL.md) for display-specific work.

- Check the selected language's compiler, runtime, FFI, and library availability on the target. For Objective-C, verify the required runtime/framework, such as GNUstep; macOS frameworks are not implied by compiler support.
- Consult target-release manpages for descriptor ownership, short I/O, EINTR, nonblocking behavior, signal safety, child reaping, sockets, and event-loop behavior. Use kqueue when it fits the workload; retain a suitable existing portable event library. Do not replace Linux-specific APIs with guessed BSD equivalents.
- Distinguish base-system tools and libraries from ports under the configured prefix, commonly `/usr/local`. Check BSD make versus GNU make, BSD utility flags, shell assumptions, library discovery, and runtime linking. Use dependency discovery already supported by the build rather than hard-coded include/library paths.
- Keep diagnostics on stderr and implement the defined exit-status/stdout contract, including broken pipes and partial output. Exercise descriptor and child-process cleanup on cancellation and timeout.
- For services, integrate with `rc(8)`/`rc.subr(8)` and use `daemon(8)` only when appropriate. Specify identity, configuration, pid/log ownership, startup dependencies, stop behavior, and restart behavior. Do not enable a service or change host configuration as a side effect of a build.
- Use Capsicum or jails where their actual capability and lifecycle model fits; identify needed resources before entering capability mode.

For packaging, follow the [Porter's Handbook](https://docs.freebsd.org/en/books/porters-handbook/). Respect PREFIX/LOCALBASE and the project's staging/DESTDIR conventions. Declare build and runtime dependencies and licenses, preserve configuration and user data on upgrades, and avoid root-dependent compilation or host writes during staging. Use poudriere for clean port builds when available, and check package contents and shared-library dependencies.

Use a clean FreeBSD build environment to expose undeclared tool and library dependencies, and exercise the installed executable with its packaged runtime dependencies. A jail can validate userspace isolation and packaging but shares its host kernel; record the jail and host versions when relevant. Follow AGENTS.md for regression, install/upgrade/removal, and evidence requirements.
