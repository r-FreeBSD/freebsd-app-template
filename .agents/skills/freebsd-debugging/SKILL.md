---
name: freebsd-debugging
description: Diagnose FreeBSD crashes, hangs, deadlocks, and incorrect behavior using process inspection, tracing, debuggers, and matching core or kernel dump symbols.
---

# FreeBSD fault diagnosis

Follow [AGENTS.md](../../../AGENTS.md) and use the existing role for the failing layer: application, kernel/driver, or assembly. This skill owns diagnosis; use [performance](../freebsd-performance/SKILL.md) for controlled optimization measurements and [native testing](../freebsd-native-testing/SKILL.md) to turn a confirmed fault into a regression.

- Capture the reproducer, expected behavior, failure timing, executable/module build, and relevant logs before changing the system. Distinguish a crash, blocked process, livelock, resource exhaustion, and ordinary slow progress.
- Start with bounded observation: inspect the affected PID's threads, files, mappings, and wait state using available facilities such as `ps`, `procstat`, and `fstat`. Use `truss` or `ktrace`/`kdump` for the relevant system-call path. Check target-release flags and permissions; tracing can change scheduling and expose arguments or file contents.
- For userspace cores, retain the exact executable, libraries, and debug symbols. Use a target-capable LLDB or GDB to inspect all relevant threads, stack frames, and faulting state. Verify symbol/build matches before interpreting addresses; a plausible backtrace with mismatched binaries is unreliable.
- For kernel dumps, follow the [kernel debugging handbook](https://docs.freebsd.org/en/books/developers-handbook/kerneldebug/) and the matching kernel's debugger tools and symbols. Use INVARIANTS/WITNESS when appropriate to expose violated assumptions. The [kernel skill](../freebsd-kernel-drivers/SKILL.md) owns experimental-kernel isolation and recovery.
- Attaching a debugger may stop the process. Obtain suitable authorization before interrupting a live service or intentionally generating a crash; do not weaken host tracing restrictions globally. Protect cores and traces as potentially sensitive data.

Conclude with the evidence connecting the symptom to a cause, competing explanations still open, and the smallest reproducer. Record an unavailable probe as a gap, not a negative result. Use the [programming tools handbook](https://docs.freebsd.org/en/books/developers-handbook/tools/) and target manpages for debugger details.
