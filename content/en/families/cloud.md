---
title: "Virtualisation, cloud & network"
weight: 170
---

# Virtualisation, cloud & network {#virtualisation-cloud-network}

microVMs, guest drivers, supervision, coordination and the network between them.

| Organisation | Repos | Site | Docs | What it holds |
| --- | --- | --- | --- | --- |
| [`go-raftkit`](https://github.com/go-raftkit) | 1 | [site](https://go-raftkit.github.io/) | — | Pure-Go building blocks for Raft replicated state machines, built on hashicorp/raft. |
| [`openweft`](https://github.com/openweft) | 71 | [site](https://openweft.github.io/) | [docs](https://openweft.github.io/docs/) | weft — a Go-native microVM cloud: drivers, network, block storage, HA services, runners, clients, native apps, and the loom editor built on it. |
| [`go-virtio`](https://github.com/go-virtio) | 14 | [site](https://go-virtio.github.io/) | [docs](https://go-virtio.github.io/docs/) | Guest virtio drivers: net, blk, gpu with virgl and Venus, console, rng, vsock, balloon, fs, sound, input. |
| [`go-proc`](https://github.com/go-proc) | 2 | [site](https://go-proc.github.io/) | [docs](https://go-proc.github.io/docs/) | A PID-1 subreaper and process supervisor, and the restart state machine that decides when to try again. |
| [`go-coord`](https://github.com/go-coord) | 1 | [site](https://go-coord.github.io/) | [docs](https://go-coord.github.io/docs/) | Cross-host coordination on etcd v3: host liveness, watches, leader election. |
| [`go-net-dhcp`](https://github.com/go-net-dhcp) | 1 | [site](https://go-net-dhcp.github.io/) | [docs](https://go-net-dhcp.github.io/docs/) | A dependency-free DHCPv4 server library. |
| [`go-net-dns`](https://github.com/go-net-dns) | 4 | [site](https://go-net-dns.github.io/) | [docs](https://go-net-dns.github.io/docs/) | DNS: a server configured in HCL, its command-line client and the library they share, and a library that validates and normalises host and service names per the RFCs. |
| [`go-net-health`](https://github.com/go-net-health) | 2 | [site](https://go-net-health.github.io/) | [docs](https://go-net-health.github.io/docs/) | Active health probes — stateless TCP and HTTP checks folded into a rolling verdict. |
| [`cloud-pool-managers`](https://github.com/cloud-pool-managers) | 4 | [site](https://cloud-pool-managers.github.io/) | [docs](https://cloud-pool-managers.github.io/docs/) | VM pool management; and, separately, the GARM providers that run ephemeral CI runners, on OpenStack instances or as macOS Tart VMs over SSH. |
| [`claimward`](https://github.com/claimward) | 6 | [site](https://claimward.github.io/) | [docs](https://claimward.github.io/docs/) | A WireGuard VPN with OIDC: the server, the client, and desktop apps for macOS, Linux and Windows. |
| [`go-wasmcontainers`](https://github.com/go-wasmcontainers) | 10 | [site](https://go-wasmcontainers.github.io/) | [docs](https://go-wasmcontainers.github.io/docs/) | A container engine for WASI workloads, speaking the Docker Engine API: the engine, a Containerfile builder, Compose, a terminal playground, a dashboard, a classroom relay, and GPU access through wasi-nn and wasi:webgpu. |
| [`go-supervise`](https://github.com/go-supervise) | 1 | — | — | A cross-platform service supervisor for Linux, macOS and Windows, beside go-proc's PID-1 half. At design stage: the layered configuration compiles to a resolved plan or a typed refusal, and nothing is supervised yet. |

Counts are public repositories that hold code; brand, docs and landing
repositories are excluded.
