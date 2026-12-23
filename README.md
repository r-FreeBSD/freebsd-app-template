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

[`AGENTS.md`](AGENTS.md#freebsd-roles-and-skills) routes coding agents to four existing roles: [Unix engineer](.agents/roles/unix-engineer.md), [kernel and driver engineer](.agents/roles/kernel-driver-engineer.md), [application engineer](.agents/roles/unix-application-engineer.md), and [assembly engineer](.agents/roles/assembly-engineer.md). Its skill catalog covers eleven focused workflows across FreeBSD development, diagnosis, testing, performance, networking, storage, and jails. Each skill contains its own technical procedures and refers to shared requirements in `AGENTS.md`.

#### Use a role and skill

Open the agent in the repository checkout you want it to change. Read the [role and skill catalog](AGENTS.md#freebsd-roles-and-skills), choose the role responsible for the work, and select only the relevant skills. Roles define responsibilities; skills provide procedures. Selecting a role does not start another agent.

For an application change, use a prompt such as:

```text
Read AGENTS.md and .agents/roles/unix-application-engineer.md.
Use $freebsd-userspace to implement the change described below.
First inspect the existing entry points, callers, build files, and tests.
Follow this repository's interfaces and conventions and make the smallest
complete change. Run the relevant existing checks and report what was verified
on FreeBSD separately from checks on another host.

Change: [describe the behavior and acceptance criteria]
```

For fault diagnosis, request `$freebsd-debugging` with the role for the failing layer. For machine-level work, read `.agents/roles/assembly-engineer.md` and request `$freebsd-assembly`. Use additional skills only when their procedures are needed.

Compatible agents can discover skills in `.agents/skills/` and accept `$skill-name` invocation. If your tool does not support that convention, explicitly tell it to read the corresponding file, such as `.agents/skills/freebsd-userspace/SKILL.md`. No global installation is required for explicit file-based use. Role files are ordinary Markdown, not automatic agent registrations.

#### Adopt the guidance in an existing repository

Bring the `.agents/roles/` and `.agents/skills/` files into the target repository, retaining their relative layout so links resolve. If those directories already exist, review and merge the needed files without overwriting unrelated instructions. Keep referenced skills available too.

Preserve the target repository's `AGENTS.md`. Merge the relevant shared guidance and role/skill routing from this template into it, adjusting links for its layout. Read applicable instructions in subdirectories as well. The target project's architecture, naming, dependencies, and build conventions must guide its work; this template supplies engineering procedures, not another project's requirements.

#### Ground the agent in the actual project

Before editing, have the agent confirm the checkout root, remote, branch, and working-tree state. These read-only commands help establish identity:

```sh
git rev-parse --show-toplevel
git remote -v
git branch --show-current
git status --short
```

Keep durable project facts in the target repository's `AGENTS.md`, README, or an existing project-notes file. Record the actual source entry points, build/test commands, configuration and packaging paths, intended FreeBSD release/architecture, and compatibility constraints. Link to existing authoritative files instead of copying their contents; this template provides [project notes](docs/PROJECT_NOTES.md) as a starting point.

Start a task or a fresh agent session with:

```text
Ground this task in this checkout before proposing changes. Read AGENTS.md,
README.md, applicable subdirectory instructions, and the files they reference.
Confirm the repository identity and identify the source, callers, tests, build
definitions, and configuration relevant to the task, citing actual file paths.
Verify build commands against the checked-in build files and target-specific
APIs against the matching FreeBSD manuals/source. Treat missing information
as unknown and identify the gap. Do not import assumptions or preferences
from another project. Then use the relevant role and skills for this task.

Task and acceptance criteria: [describe the requested outcome]
FreeBSD target and test environment: [supply known details or ask it to inspect]
```

Recheck those facts when the checkout, branch, or target changes. Instructions provide context; code inspection and executed checks provide evidence.

## Data, permissions, and privacy

Document what data is read, stored, exported, or sent over the network, where it is kept, and how users can remove it. Explain any required permissions and how privileged actions are authenticated and authorized.

## License and third-party material

This repository starts under the MIT License in [`LICENSE`](LICENSE). If you choose another supported community license, update `LICENSE` and this section before accepting contributions. List dependencies and notable assets with their source, license, and required attribution. Preserve upstream notices; consult [`AGENTS.md`](AGENTS.md) before reusing FreeBSD or third-party code.
