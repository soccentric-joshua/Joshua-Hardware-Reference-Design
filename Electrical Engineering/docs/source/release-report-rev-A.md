# Joshua rev-A Release Report

## 1. Summary
Joshua rev-A is a PoE 802.3bt Type 3 Class 6 edge-AI box camera MAIN board: TI AM62A74AUMHAAMBR chip-down, 4 GB LPDDR4 x32, 64 MB OSPI NOR, 32 GB eMMC 5.1 HS200, microSD, Wi-Fi 6/BLE CC3301MOD, optional FPD-Link III / LTE FULL, isolated RS-485/CAN FD/DI/DO on one M12, 22-pin CSI-2, micro-HDMI setup, IR ring cable interfaces, 70 x 100 mm 10-layer ENIG PCB. Variants: STD and FULL.

## 2. Gate Table
All gates Phase 0-10 are recorded in `docs/gates.md`; `make check` runs ERC (0 errors), DRC (0 errors, unconnected plane islands tracked as documented warnings), 11 EE verification scripts, 11-point enclosure fit check, and output completeness.

## 3. Deviations
See `docs/deviations.md` (DV-1..DV-12, ⚠ vendor items).

## 4. ⚠ Items Verified / Open
The ⚠ MPN/vendor-drawing items in `docs/datasheets.md` are recorded for first-article confirmation: LPDDR4, PMIC NVM ordering code, eMMC/OSPI alternates, CC3301MOD/EG915U, IT66121/DS90UB954/mux, connectors and magnetics. IR current cap computation is in `docs/ir-safety.md` (350 mA/string, IEC 62471).

## 5. Known Risks / Prototype Must Prove
Run T1-T14 in `docs/test-spec.md`; first-article X-ray on all BGA/QFN, DDR stress, PoE Class 4/6 power levels, hi-pot, IP66 leak test, thermal chamber -30/+50 C with solar lamp, service USB-DFU through hub, vibration first mode >=150 Hz.

## 6. Contract Change Proposal
See `docs/contract-change-proposal.md` (HAL GPU/PCIe/USB3/64-bit memory removed; manifest pru-icss/mcu-c55 replaced; GPIO lines and audio-out documented).

## 7. CM Package
`make release` creates `build/release/Joshua-rev-A-mfg.zip` and `build/release/Joshua-rev-A-enclosure.zip` and prints SHA-256 digests. Contents per EE F.3 and ME E.2.
