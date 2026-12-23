---
name: freebsd-x11-desktop
description: Create or debug FreeBSD graphical Unix applications and X11 integration, including toolkit choice, event loops, ordinary-user execution, accessibility, and desktop packaging.
---

# FreeBSD graphical applications and X11

Follow [AGENTS.md](../../../AGENTS.md). Identify the actual OS/release, desktop, display protocol, window manager, GPU/rendering path, and toolkit versions. Treat DISPLAY, WAYLAND_DISPLAY, and session variables as clues; verify the connection actually used. Distinguish native X11, native Wayland, and Xwayland results.

For a new desktop utility prefer Rust with egui/eframe; never use Tk/Tkinter. Follow the fileexplorer layout direction: clear sidebar navigation, generous spacing, and readable controls. Use the active desktop's colors and fonts, including light themes and custom accents; dark surfaces and blue accents are the preferred fallback only when theme values are unavailable. Preserve contrast and scaling. For an established Qt, GTK, C++, or GNUstep application, extend its existing toolkit and architecture unless replacement is requested. Verify target support for toolkit backends, native libraries, and accessibility bridges before committing to them.

- Use toolkit facilities for windows, input, rendering, clipboard, dialogs, and accessibility before direct Xlib/XCB. If direct X11 is required, consult the target's `X(7)` and library manuals, [ICCCM](https://www.x.org/releases/current/doc/xorg-docs/icccm/icccm.html), and [EWMH](https://specifications.freedesktop.org/wm-spec/latest/) for the relevant protocol contracts.
- Keep blocking I/O and privileged work off the UI event loop. Handle cancellation and worker results without mutating toolkit state from unsupported threads; close workers and release native resources on exit.
- Respect window-manager focus and close protocols, keyboard layouts, selection ownership and clipboard transfer, text input/IME, display scaling, and multi-monitor geometry where relevant. Verify GL/Vulkan/software rendering on the actual FreeBSD graphics stack; a successful Rust build does not establish a working backend.
- Never run the GUI as root, disable X access control with `xhost +`, or copy session cookies into privileged helpers. X11 access carries broad session trust; do not describe an X11 client as securely isolated solely because it runs in a jail. Authenticate and authorize each narrow privileged action using facilities verified on the target.
- Install desktop entries, icons, MIME associations, and required runtime libraries through the package. Follow desktop file specifications and use `desktop-file-validate` if available. Respect user settings and do not silently replace associations or alter session startup.

Test ordinary-user launch from the desktop and terminal, close/relaunch, keyboard-only navigation, focus, readable scaling, error/cancellation paths, and relevant clipboard or file-dialog behavior. Check actual semantic names/roles and screen-reader operation on the target accessibility bridge; inspect with the available tools rather than treating toolkit support as proof. Xvfb can cover limited headless X11 behavior but does not establish compositor, GPU, physical input, or accessibility acceptance.

Report the exact display/session/backend and which GUI, keyboard, accessibility, and package workflows ran. Record FreeBSD, GhostBSD, and NetBSD desktop results independently.
