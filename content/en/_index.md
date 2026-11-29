---
title: "The ecosystem"
weight: 10
---

# The pure-Go ecosystem {#the-pure-go-ecosystem}

**335 organisations. 892 public code repositories. No C anywhere.**

`go-desktop` holds the index — a way to find a capability without already knowing
which organisation owns it — and [the tool](https://github.com/go-desktop/catalog)
that generates it, so that no number on these pages is typed by hand. It also holds
thin cross-OS desktop-session facades over the per-OS organisations (go-macos,
go-freedesktop, go-mswin); [`sessionwatch`](https://github.com/go-desktop/sessionwatch)
(lock, unlock, sleep, resume and shutdown events on macOS, Linux and Windows) is the
first.

Every library in the map is written in Go and compiled with `CGO_ENABLED=0`. That
is not a stylistic preference. It is what makes one binary cross-compile to six
architectures, run inside a browser as WebAssembly, and boot on bare metal without
a libc — three things a single cgo dependency takes away permanently.

## How the map is organised {#how-the-map-is-organised}

**One organisation per domain, one repository per capability.** A program that
needs an ext4 reader takes an ext4 reader, not a storage framework. This is why
there are 335 organisations rather than a handful of monorepos: the unit of reuse
is the capability, and a capability that lives in its own module can be depended
on without dragging in the rest of its family.

The consequence to be aware of is that the map itself has to be maintained — which
is what this site is for. Before building anything, look here first: the recurring
failure mode in an ecosystem this wide is rebuilding something that already exists
one organisation over.

## Where to start {#where-to-start}

- **[Find a capability]({{< relref "finding.md" >}})** — a lookup from what you need to where it lives.
- **[What every repository is held to]({{< relref "standards.md" >}})** — the conformance standard, in full.
- The 21 families, in the navigation on the left.
- **[Ruby gems]({{< relref "gems.md" >}})** — the 195 per-gem organisations, alphabetically.
- **[Held, not yet built]({{< relref "reserved.md" >}})** — the names that are held but hold nothing.

## Reading a count {#reading-a-count}

Every repository count on this site is the number of **public repositories that
hold code**. The four infrastructure repositories every organisation carries —
`.github`, `brand`, `docs` and `<org>.github.io` — are excluded, because counting
them would inflate a one-library organisation to five.

Counts were measured against the live GitHub organisation list rather than
recalled, and the generated pages carry no hand-typed numbers.
