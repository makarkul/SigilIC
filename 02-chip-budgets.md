# Java Card 5G SIM chip: memory, area and block budgets

Draft 1, 19 Dec 2026. Follows [01-price-point-and-requirements.md](01-price-point-and-requirements.md).
All area, gate-count and timing figures are my estimates from general process knowledge. None comes from a foundry design kit or a vendor quote; they need to be replaced with real macro data before any commitment.

## 1. Conclusion

- The ₹6 price allows about **0.84 mm² of silicon** per die (0.95 mm² including scribe, on a 300 mm wafer).
- A Java Card 5G SIM **fits that budget on 55 nm embedded flash with no slack**, and only after trimming: 384 KB of flash, and 3DES, SHA-256 and Keccak done in software.
- It **does not fit on 90 nm**. The flash alone would take most of the die.
- Dropping 5 V support is the cheapest remaining saving and should be tested with card makers.

## 2. Memory budget

| Content | Size (est.) |
|---|---|
| Java Card VM, API, GlobalPlatform | 110 to 130 KB |
| USIM, ISIM, toolkit, OTA, remote file and applet management | 70 to 90 KB |
| Crypto library, drivers, boot, patch area | 40 to 50 KB |
| **OS subtotal** | **220 to 270 KB** |
| Operator space: file system, applets, keys ("128K" in tenders) | 128 KB |
| **Total flash** | **350 to 400 KB → 384 KB baseline** |
| RAM | 16 KB |

The OS size is the largest uncertainty. A compact, purpose-built OS lands near 220 KB; a licensed general-purpose one can exceed 300 KB and would break the area budget.

## 3. Area budget, 55 nm embedded flash

| Block | Area (mm²) | Share |
|---|---|---|
| Flash macro, 384 KB, with pumps and sensing | 0.28 | 34% |
| Digital logic, about 150,000 gates | 0.25 | 30% |
| RAM, 16 KB | 0.08 | 10% |
| Analog: regulator, reset, oscillator, sensors, noise source | 0.08 | 10% |
| Pads, ESD, seal ring | 0.06 | 7% |
| Shield routing and placement margin | 0.08 | 10% |
| **Total** | **0.83** | |
| Budget | 0.84 | |

On 90 nm the same flash macro is roughly 0.6 to 0.7 mm² and the logic roughly 0.5 mm², against a 0.75 mm² budget. The Java Card tier therefore needs 55 nm or 40 nm.

## 4. Logic budget

| Block | Gates (est.) | Decision |
|---|---|---|
| 32-bit CPU with memory protection and security extensions | 40,000 | Hardware |
| Elliptic-curve accelerator, 256-bit, side-channel hardened | 45,000 | Hardware; needed for SUCI timing |
| AES-128/256, masked | 25,000 | Hardware; used by Milenage and OTA |
| ISO 7816 interface, timers, CRC, interrupt and clock control | 12,000 | Hardware |
| Memory and bus encryption, integrity checks | 12,000 | Hardware |
| Sensor logic, random number post-processing, lifecycle control | 10,000 | Hardware |
| Test and scan logic, disabled after wafer test | 6,000 | Hardware |
| **Total** | **150,000** | |
| 3DES | (8,000) | Software; legacy use only |
| SHA-256 | (15,000) | Software |
| Keccak for TUAK | (15,000 or more, masked) | Software; TUAK is rarely deployed |

## 5. Performance targets

| Operation | Target |
|---|---|
| Milenage authentication, card side | under 100 ms |
| SUCI calculation, either profile | under 250 ms |
| One elliptic-curve scalar multiplication | under 40 ms |
| Answer to reset to first command | within ISO 7816-3 limits |
| Supply current | within ETSI TS 102 221 limits per voltage class |

SUCI needs two scalar multiplications. In software on a small 32-bit core each takes several hundred milliseconds, which is why the accelerator stays in hardware.

## 6. Trade-offs still open

| Option | Saves | Risk |
|---|---|---|
| Drop 5 V (class A), keep 3 V and 1.8 V | Thick-oxide I/O and regulator area, about 0.02 to 0.03 mm² | Some tenders still ask for 5 V; current phones do not need it |
| 320 KB flash instead of 384 KB | about 0.04 mm² | Only works with a very compact OS |
| 40 nm instead of 55 nm | Flash and logic shrink by roughly a third | Higher wafer and mask cost; fewer foundry choices |
| 12 KB RAM | about 0.02 mm² | Limits Java Card transaction buffer and applet headroom |

## 7. What this means for the next steps

1. **Process:** 55 nm embedded flash on 300 mm is the working baseline. The flash macro's real size and price decide whether the budget holds.
2. **Operating system:** the OS footprint is a design input, not a later choice. It should be fixed before the flash size is.
3. **CPU core:** about 40,000 gates is available. A small RISC-V core fits; the security hardening and certification evidence are the real cost.
4. **Test:** with five pads and about 70,000 dies per wafer, wafer test cost per die needs its own budget.
