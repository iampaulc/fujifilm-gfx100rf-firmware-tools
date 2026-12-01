# fujifilm-gfx100rf-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm GFX100RF** (`GXUP0008.DAT`, v1.20).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **GFX100RF** |
| **Processor** | Unknown |
| **Firmware File** | `GXUP0008.DAT` (v1.20, 106.61 MB) |
| **Container Type** | Type 8 |
| **Support Status** | **READ-ONLY (ECDSA P-256 72B)** |
| **SHA-256** | `414a5ddec3c858c24e0193f0a1c0e7720b95dc6f7d47422b60030c06a165db84` |
| **Decompiled Functions** | **3** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x8602bc.bin` | `0x8602bc` | 64-bit | `0x11c1000` | `0x15c11c0` | 1 | `decompiled/stream_02_0x8602bc.c.gz` |
| `stream_03_0xfa02bc.bin` | `0xfa02bc` | 64-bit | `0x2be3000` | `0x2c27fa4` | 1 | `decompiled/stream_03_0xfa02bc.c.gz` |

## Usage

Inspect or unpack your own official `GXUP0008.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info GXUP0008.DAT
node open-camera-firmware.mjs unpack GXUP0008.DAT unpacked/
```
