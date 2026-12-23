# New FreeBSD application

This repository was created from the r-FreeBSD community template. **r-FreeBSD is an independent community project, not affiliated with, endorsed by, or an official part of the FreeBSD Project.** Beginners and experienced contributors are welcome to share ideas, learn, mentor, and build together. See the [plain-language getting started guide](https://github.com/r-FreeBSD/.github/blob/main/GETTING_STARTED.md).

> Replace this README with the project's name and real details before inviting contributors.

## What problem does this solve?

Describe the users, their problem, and why this project exists. Before building, check the [r-FreeBSD project catalog](https://github.com/r-FreeBSD/.github/blob/main/PROJECTS.md), organization repositories, and FreeBSD packages. Link related projects and explain why this work should join, extend, or remain separate from them.

## Status and supported targets

- **Status:** idea / prototype / usable / maintained (choose one and explain)
- **FreeBSD releases and architectures checked:**
- **Desktop environments and install methods checked:**
- **Known platform gaps:**

Do not claim a target is supported based on source inspection alone. See [`AGENTS.md`](AGENTS.md) for the evidence expected for builds, runtime, GUI, and package checks.

## Build, run, and contribute

Add the exact commands and dependencies for the chosen implementation. Describe how a new contributor can run the app and focused checks. Keep unfinished work and checks not run explicit. The organization provides default issue and pull request templates; see [contributing](https://github.com/r-FreeBSD/.github/blob/main/CONTRIBUTING.md).

### Agent roles and skills

[`AGENTS.md`](AGENTS.md#freebsd-roles-and-skills) routes coding agents to a KISS-focused [Unix engineer](.agents/roles/unix-engineer.md), [kernel and driver engineer](.agents/roles/kernel-driver-engineer.md), [application engineer](.agents/roles/unix-application-engineer.md), and [assembly engineer](.agents/roles/assembly-engineer.md). The repository includes five focused skills for system/manpage research, kernel and driver development, assembly and ABIs, userspace and packaging, and X11 desktop applications. They cover tool selection across C, C++, Rust, Python, shell, Zig, Objective-C, and assembly, with source-backed history and separate verification for FreeBSD, NetBSD, and GhostBSD.

For example, ask an agent: “Use the Unix engineer role and `$freebsd-userspace` to implement this CLI on our stated FreeBSD target,” or “Read the kernel role and `$freebsd-kernel-drivers` before changing this driver.” Compatible agents discover skills under `.agents/skills/`; other agents can follow the links in `AGENTS.md`. No global install or agent service is required. Carry these files into projects created from the template and keep project-specific instructions current.

## Data, permissions, and privacy

Document what data is read, stored, exported, or sent over the network, where it is kept, and how users can remove it. Explain any required permissions and how privileged actions are authenticated and authorized.

## License and third-party material

This repository starts under the MIT License in [`LICENSE`](LICENSE). If you choose another supported community license, update `LICENSE` and this section before accepting contributions. List dependencies and notable assets with their source, license, and required attribution. Preserve upstream notices; consult [`AGENTS.md`](AGENTS.md) before reusing FreeBSD or third-party code.
