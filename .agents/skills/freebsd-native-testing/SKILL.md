---
name: freebsd-native-testing
description: Create and run FreeBSD regression and integration tests with existing harnesses or ATF/Kyua, including isolated fixtures, cleanup, and reproducible target results.
---

# FreeBSD native regression testing

Follow [AGENTS.md](../../../AGENTS.md) under the role responsible for the code being tested. This skill owns test construction and execution; [userspace](../freebsd-userspace/SKILL.md) owns package mechanics and [jails](../freebsd-jails/SKILL.md) owns jail provisioning.

- Locate the existing tests, build integration, and runner before choosing a framework. Keep an established harness; use ATF and [Kyua](https://github.com/freebsd/kyua) when they fit FreeBSD system tests. Check installed versions, target manpages, and nearby tests rather than assuming the full test suite is present.
- Express the changed behavior through public commands or interfaces. A regression should fail for the original defect and pass after the fix; avoid tests that merely repeat implementation details. Include only failure cases relevant to that behavior.
- Give each test owned temporary paths and deterministic inputs. Declare prerequisites, privileges, and timeouts through the runner's supported metadata. Clean up children, mounts, sockets, and other acquired resources on failure as well as success; prevent one test from depending on another's state.
- Build through the project's test targets and register new tests with its existing Makefiles/Kyuafiles as applicable. Run the smallest useful selection first, then integration checks justified by the changed boundary. Preserve runner exit status and result artifacts; distinguish skip, expected failure, timeout, and pass.
- Run as an ordinary user unless the selected test requires privilege. Use disposable FreeBSD environments for tests that change services, networking, storage, or kernel state. A jail cannot independently test a different kernel; boot and module tests require the kernel skill's VM/recovery procedure.

Record source/build revisions, host and guest/jail versions, the exact selection, prerequisites, and results. Re-run the same test after cleanup to expose leaked state when the test creates persistent resources. Use [debugging](../freebsd-debugging/SKILL.md) for unexplained failures rather than hiding them with retries.
