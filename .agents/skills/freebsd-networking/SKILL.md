---
name: freebsd-networking
description: Diagnose and configure FreeBSD interfaces, addressing, routing, DNS, IPv6, and packet filtering with explicit topology, bounded captures, and recoverable network changes.
---

# FreeBSD network engineering

Follow [AGENTS.md](../../../AGENTS.md) with the Unix engineer role. Use [jails](../freebsd-jails/SKILL.md) for VNET ownership and jail lifecycle, and [kernel/drivers](../freebsd-kernel-drivers/SKILL.md) for driver implementation. Consult the [network handbook](https://docs.freebsd.org/en/books/handbook/network/) and target manpages.

- Map the actual path: host or jail, interface, link, address family, subnet, gateway, resolver, filters, and remote endpoint. Identify who manages each interface and resolver configuration before editing generated files. Capture active state and persistent configuration separately.
- Diagnose from the failing layer outward using targeted `ifconfig`, routing-table, socket, and resolver queries. Distinguish link failure, missing address, wrong route, DNS failure, filtered traffic, and application failure. Test IPv4 and IPv6 independently when both matter; failed ICMP alone does not establish that an application port is unreachable.
- Use bounded `tcpdump` captures on the relevant interface with a narrow filter. Protect captured payloads and correlate both ends where possible. Account for offload and capture-location effects before declaring packets malformed or absent.
- Identify the active filtering system before changing rules: PF, IPFW, and IPFilter are distinct. Validate the proposed rules with the target tool's supported checks, scope changes to the owned rules, and preserve management access. Never flush a host ruleset or enable forwarding as an incidental diagnostic step.
- Before applying interface, route, firewall, or resolver changes, establish console/out-of-band recovery or a tested timed rollback appropriate to the target. Show the exact change and restoration path. Avoid restarting all networking over the only remote connection; retain existing addresses and routes until the replacement path is verified where possible.

Verify the required connection from the intended source and check persistent behavior after an authorized restart when relevant. Record which layer failed and which observation established recovery, including remaining IPv6, DNS, or remote-path gaps.
