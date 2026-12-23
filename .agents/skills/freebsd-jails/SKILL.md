---
name: freebsd-jails
description: Provision and troubleshoot FreeBSD jail lifecycles, VNET networking, filesystem grants, devfs rules, resource limits, and host/jail compatibility.
---

# FreeBSD jail engineering

Follow [AGENTS.md](../../../AGENTS.md) with the Unix engineer role. Use the [jail handbook](https://docs.freebsd.org/en/books/handbook/jails/) and target-release `jail(8)`/`jail.conf(5)` manuals. This skill owns jail provisioning; [networking](../freebsd-networking/SKILL.md) owns packet-path and host-filter diagnostics, [storage](../freebsd-storage/SKILL.md) owns dataset/backup operations, and [native testing](../freebsd-native-testing/SKILL.md) owns test cases.

- Identify the host kernel, jail userland release/architecture, base source, management tool, and owner of the jail configuration. Follow the existing manager instead of mixing its generated configuration with ad hoc edits. Check supported host/userland compatibility against the target documentation; jails share the host kernel and cannot validate an independent kernel.
- Define the jail's root, hostname, identity, service, required files/devices, network mode, and resource needs. Separate immutable base files from writable application state where the existing setup supports it. Specify only necessary mounts, devfs access, and `allow.*` capabilities; a shared host path is an explicit host-data grant.
- Choose shared-stack addressing or VNET to match the requirement. For VNET track ownership of epair interfaces, bridges, routes, and DNS configuration. Coordinate changes through the networking skill; do not enable forwarding, NAT, or broad firewall rules as an automatic provisioning side effect.
- Set resource controls only through supported host facilities, checking availability and effective limits. Do not describe a jail as a VM or assume default jail configuration isolates every resource. Avoid exposing host management sockets, unrestricted devices, or writable base paths.
- Exercise start, service health, stop, and restart; track child processes, mounts, interfaces, and resource rules created by this jail. Clean up only owned resources and preserve persistent data on ordinary stop/removal. Before upgrades or destructive removal, identify a tested backup/restore path and affected dependents.

Verify behavior from inside the jail and inspect host-side state after teardown. Record the boundary actually tested, including host kernel constraints; use a disposable VM when the workload requires a separate kernel or potentially dangerous host changes.
