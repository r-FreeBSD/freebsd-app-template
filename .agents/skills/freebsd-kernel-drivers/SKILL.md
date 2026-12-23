---
name: freebsd-kernel-drivers
description: Implement, compile, debug, or review FreeBSD kernel code, KLDs, and device drivers with matching source, lifecycle and ABI checks, and isolated runtime validation.
---

# FreeBSD kernel and driver work

Follow [AGENTS.md](../../../AGENTS.md). Establish the target release, architecture, kernel configuration, source revision, device IDs, and intended userspace callers before selecting an interface. Use the matching source's nearby driver as a pattern; consult [driver basics](https://docs.freebsd.org/en/books/arch-handbook/driverbasics/) and target-release section 9 manuals. Handbook examples introduce concepts; check their APIs against current target source.

## Design and implement

- Verify that kernel code is necessary. Reuse existing subsystem interfaces rather than adding a private device or ioctl when a supported interface suffices.
- Trace probe, attach, partial-attach failure, detach, suspend/resume where applicable, and module load/unload. Track resources and unwind only acquired resources in the correct order. Do not unload with live references or callbacks.
- For newbus, bus resources, interrupts, and DMA, verify the applicable `device_*`, `bus_*`, and `bus_dma(9)` contracts. Handle DMA constraints, map synchronization, interrupt teardown, and hardware ordering explicitly; do not substitute virtual addresses or `volatile` for those contracts.
- State lock ownership and ordering. Determine whether each path can sleep, including allocation, copy operations, interrupt handlers, callouts, and taskqueues. Drain deferred work before freeing its state. Use the subsystem's locking and reference conventions.
- Validate userspace lengths, integer arithmetic, commands, and credentials. Use the appropriate copy interfaces rather than dereferencing userspace pointers. Initialize output to avoid exposing kernel data. Review ioctl layout, padding, pointer widths, and supported compat ABIs together with all callers.
- Keep source style consistent with the target's `style(9)`. Comment non-obvious lifetime, ordering, hardware, or compatibility constraints, with provenance for copied code and hardware quirks.

## Compile and verify

An out-of-tree KLD commonly uses `KMOD`, `SRCS`, and `.include <bsd.kmod.mk>`; inspect the actual module Makefile and target source's build instructions first. Use FreeBSD make and the intended source tree, for example `make SYSDIR=/path/to/matching-src/sys` when the module supports it. Record the exact command, source revision, kernel config, compiler, and output. A full kernel uses its source tree's documented buildkernel workflow; avoid replacing it with an ad hoc compiler invocation.

Build without installing first. Loading, unloading, installing, rebooting, or device passthrough requires a suitable authorized test target. Use a disposable VM with a snapshot, console access, and known-good kernel/module recovery; a jail shares the host kernel. Do not assume a compiled module matches the running kernel's ABI or options, or arrange automatic loading before validation.

Exercise successful use, malformed requests, permission denial, allocation/attach failure, repeated lifecycle operations, concurrent access, and teardown with outstanding work as applicable. Use [native testing](../freebsd-native-testing/SKILL.md) for regression construction and [debugging](../freebsd-debugging/SKILL.md) for fault tracing and crash dumps. Real-device DMA, interrupts, suspend/resume, and calibration require hardware evidence.

Report compilation, VM load/use/unload, and physical hardware acceptance separately. Include unresolved races or teardown gaps; successful compilation proves none of these runtime properties.
