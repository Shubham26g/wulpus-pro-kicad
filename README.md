# WULPUS PRO – KiCad hardware files

KiCad version of the **WULPUS PRO acquisition development board**. WULPUS PRO is a wearable ultra-low-power ultrasound platform from ETH Zurich (PULP-Bio), and the successor of [pulp-bio/wulpus](https://github.com/pulp-bio/wulpus).

The design was converted from the original Altium Designer project (`hw/wulpus_pro_acq_pcb_dev_board`) to KiCad format.

| Folder | Contents | Open this |
|---|---|---|
| `wulpus_pro_acq_pcb/` | Schematic sheets (power, MSP430, TX path, HV mux / T-R switch, RX path, RX low-pass filter, host connector) and PCB | `wulpus_pro_acq_pcb.kicad_pro` |

The Altium symbol libraries (`*.SchLib`) are kept next to the project because `sym-lib-table` refers to them.

## Notes on the conversion

Converting from Altium doesn't carry over the design rules, and footprint links still point to the original Altium libraries. Before fabricating:

- set the real clearances and track/via sizes in *Board Setup → Constraints*, then run DRC;
- run *Update PCB from Schematic* (F8) to sync net names;
- compare against the original Gerbers and the ERRATA in the upstream design.

## License

The hardware design files are licensed under the **Solderpad Hardware License v0.51** (`SHL-0.51`); see [`LICENSE`](LICENSE).

Copyright (C) 2023 ETH Zurich. All rights reserved. Original design by the PULP-Bio group at ETH Zurich.

**Changes from the original:** the Altium Designer files were converted to KiCad format. No intentional design changes were made.
