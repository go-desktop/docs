---
title: "Desktop & widgets"
weight: 50
---

# Desktop & widgets {#desktop-widgets}

One widget toolkit, every surface it paints on, and the platform plumbing a real desktop needs.

| Organisation | Repos | Site | Docs | What it holds |
| --- | --- | --- | --- | --- |
| [`go-gtk`](https://github.com/go-gtk) | 1 | [site](https://go-gtk.github.io/) | [docs](https://go-gtk.github.io/docs/) | GTK4 driven from pure Go over purego, CGO=0 — the Linux native-toolkit bridge for go-widgets, sibling of go-macos/objc. |
| [`go-widgets`](https://github.com/go-widgets) | 28 | [site](https://go-widgets.github.io/) | [docs](https://go-widgets.github.io/docs/) | The widget toolkit and every surface it paints on: the painter seam, MVVM, a declarative skin engine, a terminal back-end, a native window on X11, Wayland, Cocoa and Win32, application lifecycle with a system tray, a real Android APK, and a desktop shell. |
| [`go-freedesktop`](https://github.com/go-freedesktop) | 12 | [site](https://go-freedesktop.github.io/) | [docs](https://go-freedesktop.github.io/docs/) | freedesktop.org integration — .desktop entries, icon themes, shared MIME info, application associations, the menu tree, desktop notifications and Secret Service — over an owned X11 protocol core that also serves screen capture and the toolkit's window back-end. |
| [`go-icons`](https://github.com/go-icons) | 7 | [site](https://go-icons.github.io/) | [docs](https://go-icons.github.io/docs/) | Icon and logo packs as embedded pure-Go SVG data — Simple Icons brand marks, Devicon, Material and Seti file types, vscode-icons, and Iconoir. One repository per pack, so a program embeds the set it draws and not the other five; the drawing itself is go-gfx's `svg` package. |
| [`go-appdirs`](https://github.com/go-appdirs) | 1 | — | — | Where a file belongs on the host: the durable per-user directory a program should write to, chosen per platform, for artefacts that must outlive a run and must never land inside a repository. |
| [`go-thumbnail`](https://github.com/go-thumbnail) | 1 | [site](https://go-thumbnail.github.io/) | [docs](https://go-thumbnail.github.io/docs/) | The freedesktop Thumbnail Managing Standard cache. |
| [`go-keyring`](https://github.com/go-keyring) | 1 | [site](https://go-keyring.github.io/) | [docs](https://go-keyring.github.io/docs/) | One secret store over macOS Keychain, Windows Credential Manager and Linux Secret Service — no cgo, no CLI exec. |
| [`go-macos`](https://github.com/go-macos) | 39 | [site](https://go-macos.github.io/) | [docs](https://go-macos.github.io/docs/) | The macOS foundation, all of it CGO-free through purego: the shared Objective-C runtime bridge, real AppKit controls embedded in a Go-painted window, Keychain and Touch ID, notifications and menu-bar items, accessibility, global hotkeys, login items and launch agents, IOKit HID, DiskArbitration, hardware audio and video decode, ScreenCaptureKit capture, and virtual displays the desktop extends onto. |
| [`go-mswin`](https://github.com/go-mswin) | 10 | [site](https://go-mswin.github.io/) | [docs](https://go-mswin.github.io/docs/) | The Windows foundation: Win32 bindings and WinRT interop on combase — peer of go-macos/objc — plus what is built on them: DXGI Desktop Duplication and GDI screen capture, Direct3D 11 compute, Windows Hello and security keys as authentication factors, session and power events, and Windows services. Beside them, a registry hive reader that can edit a value in place. |
| [`wasmdesk`](https://github.com/wasmdesk) | 7 | [site](https://wasmdesk.github.io/) | [docs](https://wasmdesk.github.io/docs/) | A desktop in the browser — a Wayland-inspired compositor and window manager, a dock, a login portal, OCI app packaging and a coreutils suite. |
| [`go-gnulinux`](https://github.com/go-gnulinux) | 2 | [site](https://go-gnulinux.github.io/) | — | Linux's system interfaces in pure Go: hidraw and the authentication factors built on it — the Linux third of the platform layer, beside go-macos and go-mswin. |
| [`go-openbsd`](https://github.com/go-openbsd) | 1 | — | — | OpenBSD's kernel interfaces in pure Go, over ioctl and the route socket: network interfaces, addresses and routes. |
| [`go-authn`](https://github.com/go-authn) | 31 | [site](https://go-authn.github.io/) | [docs](https://go-authn.github.io/docs/) | Who somebody is, and what proves it — a federation's worth of identity in pure Go with no cgo: one directory model over a database, a file or LDAP, and the LDAP server that publishes it; Kerberos both ways, issuing tickets from that directory and accepting them where gokrb5 will not build; SAML as a service provider in RENATER or eduGAIN, and an OIDC provider in front of such a federation; the relying-party and token-verification halves of OpenID Connect; SSH user certificates on the GÉANT/EuroHPC CA profile with revocation lists distributed signed and expiring, beside X.509 CRLs; ACME and on-disk sources for a daemon's own TLS certificate; and the factors a policy asks for — a security key over FIDO CTAP, TOTP, WireGuard keys — with the rule that decides whether enough of them answered. |
| [`go-aiquota`](https://github.com/go-aiquota) | 5 | [site](https://go-aiquota.github.io/) | [docs](https://go-aiquota.github.io/docs/) | A menu-bar application on the toolkit: AI usage quotas across several accounts, read through one go-plugin contract with a plugin per provider. |
| [`go-aosp`](https://github.com/go-aosp) | 1 | — | — | The Android side of the platform layer: what a Java host hands a CGO-free Go payload — DNS servers, HOME, TMPDIR, XDG_CACHE_HOME — so a Go binary inside an APK finds its directories the way it finds them on a desktop. |

Counts are public repositories that hold code; brand, docs and landing
repositories are excluded.
