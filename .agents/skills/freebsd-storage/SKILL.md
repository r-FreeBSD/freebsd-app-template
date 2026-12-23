---
name: freebsd-storage
description: Inspect and manage FreeBSD ZFS, UFS, GEOM, mounts, snapshots, backups, and recovery while preserving device identity and protecting existing data.
---

# FreeBSD storage engineering

Follow [AGENTS.md](../../../AGENTS.md) with the Unix engineer role. This skill owns storage state and recovery; use [kernel/drivers](../freebsd-kernel-drivers/SKILL.md) for storage-driver code. Consult the [ZFS handbook](https://docs.freebsd.org/en/books/handbook/zfs/), the handbook's storage chapters, and target manpages.

- Inventory the complete mapping before mutation: physical or virtual disk identity, GEOM providers, partitions, pools, datasets or UFS filesystems, mounts, consumers, and boot dependencies. Correlate serials/labels and topology; device numbering alone is not durable identity. Start with read-only inspection and preserve the observed state.
- Identify the actual task: capacity, permissions, mount failure, filesystem damage, device failure, snapshot management, or restore. For ZFS inspect pool health, topology, properties, space, and snapshot/clone relationships. For UFS determine mount state and the appropriate offline maintenance path; do not run repair against a live writable filesystem.
- Explain destructive scope before formatting, repartitioning, repair, forced import, rollback, recursive destruction, or device replacement. Establish a verified backup/recovery path and exact target selection before obtaining approval for destructive operations. A snapshot on the same pool does not protect against losing that pool.
- Preserve rollback and boot options. Check ZFS feature compatibility before enabling features or moving a pool to another system; some changes cannot be undone. Inspect snapshot holds, clones, replication state, and active consumers before removal. Do not assume boot environments cover independent datasets or UFS installations.
- For backup/replication, define the consistent source, destination, retention, incremental base, and interruption behavior. Protect credentials and stream contents. Verify a representative restore into a separate destination before claiming recovery works; archive creation or successful transfer alone is insufficient.

Validate changes using the intended mount/consumer, pool or filesystem health, available capacity, and recovery behavior as relevant. Reproduce dangerous cases on disposable disks or images. Report data verified, data at risk, and any untested boot or restore path explicitly.
