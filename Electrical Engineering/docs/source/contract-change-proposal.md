# Joshua Contract Change Proposal

The HAL Sitara header and board manifest list capabilities that are not present in AM62A7 silicon. Per EE §1.4 the hardware follows silicon and the following changes are proposed; nothing in the board depends on the impossible entries.

1. HAL Sitara header: remove GPU, PCIe Gen2 x1, USB 3 and the 64-bit 8 GB memory bus. AM62A7 has no GPU, no PCIe, no USB 3 and a 32-bit LPDDR4 interface.
2. Manifest: remove `pru-icss` (AM62A has no PRUSS, SPRAD85D §7.6) and replace `mcu-c55` with the C7x/R5F remoteproc names (SPRSP77F §1).
3. Manifest GPIO line numbers: hardware uses GPIO0 lines 10 (LED_SYS), 12 (REC_BTN#), 14 (CAN0_TERM) via the SoC GPIO balls mapped in `docs/am62a-pinmux.syscfg`; confirm exact line numbers at SysConfig generation or update the manifest to the documented GPIO numbers.
4. Remove audio-out entries (DV-1: input-only audio in rev A).
5. Correct the peripheral list: storage is eMMC + microSD; no NVMe on AM62A.
