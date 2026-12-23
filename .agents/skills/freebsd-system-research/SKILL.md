---
name: freebsd-system-research
description: Resolve FreeBSD API and system behavior using target-release manpages and source, including NetBSD or GhostBSD comparisons and verified Unix historical attribution.
---

# Research the target system

Follow [AGENTS.md](../../../AGENTS.md). Use this skill when an implementation depends on system semantics, availability, or provenance.

1. Identify the actual OS, release, architecture, and source revision. On FreeBSD, `freebsd-version -kru` and `uname -a` help distinguish installed/running kernel and userspace; record compiler and dependency versions when relevant. Do not run FreeBSD-specific probes on another OS and interpret failures as FreeBSD behavior.
2. Start with the target's `man` and `apropos`. Select sections explicitly: `man 2 open`, `man 3 kvm_open`, `man 4 pci`, `man 5 rc.conf`, `man 8 service`, `man 9 device_attach`. Commands belong in section 1, system calls in 2, library APIs in 3, devices in 4, formats in 5, conventions in 7, administration in 8, and kernel APIs in 9. Follow SEE ALSO and read RETURN VALUES, ERRORS, HISTORY, BUGS, and version notes.
3. Check headers and implementation in the matching source tree when manuals leave a gap. Use `rg` for symbols, read callers and subsystem tests, and inspect relevant changes with `git log` and `git blame`. Distinguish an absent API from missing optional documentation or source packages.
4. If local manuals are unavailable, use the [FreeBSD manual service](https://man.freebsd.org/) with an explicit release collection, the [Developers' Handbook](https://docs.freebsd.org/en/books/developers-handbook/), and [FreeBSD source](https://cgit.freebsd.org/src/). An online default collection or CURRENT example may differ from the target.
5. For NetBSD use its [manual collections](https://man.netbsd.org/) and matching source. For GhostBSD inspect its own release metadata, configuration, and patches as well as the corresponding FreeBSD base. Never infer driver ABI, service defaults, or package availability from the BSD family name.
6. For historical questions, trace the specific implementation through notices, HISTORY sections, source history, original papers, or release archives such as [TUHS](https://www.tuhs.org/). Git blame identifies a change, not necessarily an invention. Preserve copyright notices; qualify disputed or unverified attribution instead of inventing a date or creator.

Return the applicable interface and its constraints, the release/source evidence, and any unresolved question. Keep historical discussion proportional to the engineering decision; do not copy manuals into comments or report an online lookup as a native test.
