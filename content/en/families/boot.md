---
title: "Firmware, boot & trust"
weight: 150
---

# Firmware, boot & trust {#firmware-boot-trust}

What runs before the kernel, and how you prove what ran.

| Organisation | Repos | Site | Docs | What it holds |
| --- | --- | --- | --- | --- |
| [`go-tpm2`](https://github.com/go-tpm2) | 9 | [site](https://go-tpm2.github.io/) | [docs](https://go-tpm2.github.io/docs/) | TPM 2.0 end to end: transports, the command layer, EFI_TCG2, measured boot, event-log replay and remote attestation. |
| [`go-coff`](https://github.com/go-coff) | 4 | [site](https://go-coff.github.io/) | [docs](https://go-coff.github.io/docs/) | PE/COFF for UEFI — an object-to-EFI linker, a signing and conversion CLI, and a self-extracting EFI packer. |
| [`go-bootloaders`](https://github.com/go-bootloaders) | 2 | [site](https://go-bootloaders.github.io/) | [docs](https://go-bootloaders.github.io/docs/) | GRUB and systemd-boot tooling, composed on the storage, UEFI and TPM stacks rather than reimplementing them. |
| [`cloud-boot`](https://github.com/cloud-boot) | 14 | [site](https://cloud-boot.github.io/) | [docs](https://cloud-boot.github.io/docs/) | Booting the machine: a TamaGo UEFI payload, a pure-UEFI loader that finds the distro kernel at runtime, a unified kernel image, an init, kernels, ISOs, a virtio-net driver, SEV-SNP attestation, and Windows boot-manager test infrastructure. Then its first boot: a pure-Go guest agent meant to replace cloud-init, which supports OpenBSD today, the builder of an OpenBSD cloud image that contains it, and a bounded HCL2 evaluator. Two of its repositories are neither bootloader nor kernel but the TinyGo runtime files without which GOARCH=riscv64 and GOARCH=loong64 cannot produce a baremetal UEFI binary at all — the prerequisite, kept where it is needed rather than waited on upstream. |
| [`nano-container-linux`](https://github.com/nano-container-linux) | 7 | [site](https://nano-container-linux.github.io/) | [docs](https://nano-container-linux.github.io/docs/) | A minimal container host — OCI initrd and PXE boot, a DNS daemon, an OpenPubKey agent. |
| [`go-redfish`](https://github.com/go-redfish) | 1 | [site](https://go-redfish.github.io/) | [docs](https://go-redfish.github.io/docs/) | A self-contained client for the DMTF Redfish API of a server's BMC, reading what a node draws out of band. |
| [`go-binfmt`](https://github.com/go-binfmt) | 3 | [site](https://go-binfmt.github.io/) | [docs](https://go-binfmt.github.io/docs/) | The executable formats around a firmware image: ELF to flat binary, Motorola SREC, Intel HEX and U-Boot uImage, and a pure-Go patchelf that reads and edits an ELF's interpreter, RPATH/RUNPATH and DT_NEEDED. |

Counts are public repositories that hold code; brand, docs and landing
repositories are excluded.
