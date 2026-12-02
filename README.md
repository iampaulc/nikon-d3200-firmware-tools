# Nikon D3200 — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (40556 functions)** for the **Nikon D3200** (`D3200_0104.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D3200_0104.bin` (13.25 MB)
- **SHA-256**: `caeb16f58049b75afd18a8457ed184f312d6d170bc9c0d2662d674dbdc9651b0`
- **Modules**: `a830m010300.bin`, `b830104a.bin`
- **Ghidra 12.2 Decompilation**: **40556 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D3200_0104.bin
node open-camera-firmware.mjs unpack D3200_0104.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D3200_0104_mod.bin --brand nikon
```
