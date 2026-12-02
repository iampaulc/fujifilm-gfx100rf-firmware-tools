# Fujifilm GFX100RF — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (3 functions)** for the **Fujifilm GFX100RF** (Unknown, Type 8) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (ECDSA P-256 72B)**
- **Firmware Tested**: `GXUP0008.DAT` (v1.20, 106.61 MB)
- **SHA-256**: `414a5ddec3c858c24e0193f0a1c0e7720b95dc6f7d47422b60030c06a165db84`
- **Ghidra 12.2 Decompilation**: **3 functions** exported across 3 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (3 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x8602bc.bin` | `0x8602bc` | 64-bit | `0x11c1000` | `0x15c11c0` | 1 | `decompiled/stream_02_0x8602bc.c.gz` |
| `stream_03_0xfa02bc.bin` | `0xfa02bc` | 64-bit | `0x2be3000` | `0x2c27fa4` | 1 | `decompiled/stream_03_0xfa02bc.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info GXUP0008.DAT
node open-camera-firmware.mjs unpack GXUP0008.DAT unpacked/
```
