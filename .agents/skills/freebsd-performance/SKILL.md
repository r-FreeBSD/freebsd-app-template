---
name: freebsd-performance
description: Measure FreeBSD CPU, memory, I/O, scheduling, and lock contention to locate bottlenecks and validate performance changes against reproducible baselines.
---

# FreeBSD performance measurement

Follow [AGENTS.md](../../../AGENTS.md) with the Unix engineer role, adding the specialist for the measured code when needed. Use [debugging](../freebsd-debugging/SKILL.md) for functional faults; this skill owns workload measurement and comparison.

- Define the user-visible metric and representative workload before tuning: latency distribution, throughput, CPU time, memory use, or I/O cost. Record hardware/VM allocation, release, build options, data size, cache state, and competing load so comparisons have a common basis.
- Start with available low-overhead observations such as `top`, `systat`, `vmstat`, and `iostat`. Separate CPU saturation, memory pressure, storage waits, and scheduler/lock contention. Interpret cumulative counters and interval samples correctly using the target manpages.
- Select DTrace or hardware-counter sampling only when it can answer a specific remaining question. Check provider/event support, kernel modules, permissions, and tool availability for the target CPU and release; see the [DTrace handbook](https://docs.freebsd.org/en/books/handbook/dtrace/) and `pmcstat(8)`. Keep probes bounded and account for their overhead. Use a suitable authorized target for required tracing modules; do not weaken production security to collect a sample.
- Compare one change at a time with repeated baseline and candidate runs under comparable conditions. Report variation and sample duration; separate warm-up, cache effects, CPU frequency changes, and virtualization noise from the proposed improvement. Recheck correctness with the existing tests.
- Avoid generic sysctl tuning lists. Explain the measured bottleneck, the mechanism addressed, and the cost shifted elsewhere. Assembly optimizations use the [assembly skill](../freebsd-assembly/SKILL.md) for ABI and instruction correctness.

Retain the workload, measurement commands, relevant counters, and before/after results. State when emulator or VM measurements cannot answer a physical CPU or device question. Do not infer causation from a single busy counter or advertise a microbenchmark as an application-wide gain.
