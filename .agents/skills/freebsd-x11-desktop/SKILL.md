---
name: freebsd-x11-desktop
description: Create or debug FreeBSD graphical Unix applications and X11 integration, including toolkit choice, event loops, ordinary-user execution, accessibility, and desktop packaging.
---

# FreeBSD graphical applications and X11

Follow [AGENTS.md](../../../AGENTS.md). Identify the actual OS/release, desktop, display protocol, window manager, GPU/rendering path, and toolkit versions. Treat DISPLAY, WAYLAND_DISPLAY, and session variables as clues; verify the connection actually used. Distinguish native X11, native Wayland, and Xwayland results.

Inspect the existing display connection and event loop before changing graphical behavior. Verify target support for display backends, native libraries, and accessibility bridges. Use [freebsd-userspace](../freebsd-userspace/SKILL.md) for compiler/runtime dependencies, service integration, and packaging mechanics.

- Use toolkit facilities for windows, input, rendering, clipboard, dialogs, and accessibility before direct Xlib/XCB. If direct X11 is required, consult the target's `X(7)` and library manuals, [ICCCM](https://www.x.org/releases/current/doc/xorg-docs/icccm/icccm.html), and [EWMH](https://specifications.freedesktop.org/wm-spec/latest/) for the relevant protocol contracts.
- Keep blocking I/O and privileged work off the UI event loop. Handle cancellation and worker results without mutating toolkit state from unsupported threads; close workers and release native resources on exit.
- Respect window-manager focus and close protocols, keyboard layouts, selection ownership and clipboard transfer, text input/IME, display scaling, and multi-monitor geometry where relevant. Verify GL/Vulkan/software rendering on the actual FreeBSD graphics stack; a successful build does not establish a working backend.
- Do not disable X access control with `xhost +` or copy session cookies into privileged helpers. X11 access carries broad session trust; do not describe an X11 client as securely isolated solely because it runs in a jail.
- Install desktop entries, icons, MIME associations, and required runtime libraries through the package. Follow desktop file specifications and use `desktop-file-validate` if available. Respect user settings and do not silently replace associations or alter session startup.

Exercise launch from the desktop and terminal, close/relaunch, focus, and relevant clipboard or file-dialog behavior in the actual session. Check the toolkit's accessibility bridge against the keyboard and screen-reader requirements in AGENTS.md. Xvfb can cover limited headless X11 behavior but does not establish compositor, GPU, physical input, or accessibility acceptance.

Include the exact display/session/backend with the evidence required by AGENTS.md.
