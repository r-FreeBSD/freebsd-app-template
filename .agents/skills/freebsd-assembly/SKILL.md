---
name: freebsd-assembly
description: Write, integrate, debug, or review assembly on FreeBSD and Unix targets, checking instruction sets, ABIs, ELF linkage, inline assembly, and machine-level correctness.
---

# FreeBSD assembly engineering

Follow [AGENTS.md](../../../AGENTS.md). Establish the target architecture, CPU baseline, endianness, word size, FreeBSD release, assembler dialect, and userspace or kernel context. Select only the required architecture, such as amd64, i386, arm64, RISC-V, or PowerPC; this list is not a claim of release or toolchain support. Use [system research](../freebsd-system-research/SKILL.md) to resolve the matching processor manual, ABI specification, and FreeBSD source definitions.

## Implement at the actual boundary

- Trace callers and declarations before writing assembly. Define argument and return layouts, caller/callee-saved registers, stack alignment, condition flags, and any floating-point or vector state. Distinguish function calls, system calls, interrupts, and context switches; their contracts are not interchangeable. Check target rules for red-zone use and kernel register state rather than copying userspace assumptions.
- Match the existing assembler and syntax. Check preprocessing for `.S` versus `.s`, symbol naming and visibility, ELF sections, relocations, PIC/PIE and TLS requirements, and unwind/debug metadata where applicable. Use the target source's assembly macros for kernel integration instead of inventing parallel entry/exit conventions.
- For inline assembly, specify inputs, outputs, register/flag/memory clobbers, and compiler constraints accurately. Check compiler-version semantics, including [Clang's extensions](https://clang.llvm.org/docs/LanguageExtensions.html) when applicable. `volatile` and compiler barriers do not replace CPU memory-ordering rules; use established atomic and bus-access primitives where suitable.
- Prefer libc wrappers for ordinary userspace system calls. If a raw entry is required, derive syscall numbers, register conventions, and error handling from the target FreeBSD source and ABI. Linux or another BSD's entry sequence is not evidence of compatibility.
- Guard optional instructions using the platform's supported feature detection and dispatch, retaining the required baseline path. Preserve executable-memory protections and existing hardening. Keep bounds and alignment contracts explicit; kernel MMIO, interrupts, and privileged instructions also require the [kernel/driver procedure](../freebsd-kernel-drivers/SKILL.md).

## Assemble, inspect, and validate

Use the project's build system and target toolchain to assemble and link with the real callers. Record target/sysroot and CPU flags when cross-compiling; a host assembler accepting instructions does not establish FreeBSD linkage or runtime compatibility. Verify which tools are installed rather than assuming LLVM tools, GNU binutils, NASM, or a particular debugger is available.

Inspect the resulting objects and final executable with available tools such as `readelf`, `elfdump`, `nm`, and [llvm-objdump](https://llvm.org/docs/CommandGuide/llvm-objdump.html). Check machine type, symbols, relocations, emitted instructions, and section permissions. Debug register, stack, and unwind behavior with a target-capable LLDB or GDB when needed.

For new behavior, add a small caller harness or regression test covering results and ABI preservation. Compare with a straightforward reference implementation when available; include applicable zero-length, boundary, unaligned, overflow, and unsupported-feature cases. Sanitizers do not automatically instrument handwritten assembly, so validate memory accesses directly. Benchmark optimizations against the original implementation on the intended CPU and workload after correctness passes.

Distinguish assembly/link checks, emulator execution, native FreeBSD execution, and actual CPU or device validation. Use AGENTS.md for shared reporting and authorization rules; kernel changes also retain the kernel skill's isolated test and recovery requirements.
