# Patches — opentitan-prim-generic

This mirror carries upstream's files exactly as upstream ships them. Every change we need is a
patch here, applied after download in file-name order with `git apply -p1` from the repository
root (heddle and soc-generator both do this, and refuse the build if a patch does not apply).
The upstream-sync workflow checks that every patch still applies before it commits a sync, so an
upstream change under a patch stops the sync instead of being masked.

| Patch | File | What and why |
|---|---|---|
| `0001-clock-gating-xilinx-bufgce.patch` | `rtl/prim_clock_gating.sv` | Under `XILINX_FPGA`, gate the clock with BUFGCE/BUFHCE (or pass it through with `NoFpgaGate`) instead of upstream's `always_latch`, which Vivado reports as an inferred latch (Synth 8-327) and our FPGA warning gate turns into an error. ASIC and simulation keep upstream's latch. |

## Flash primitives: no patch

`rtl/prim_flash.sv` and `rtl/prim_generic_flash_bank.sv` are upstream's flash model and need
OpenTitan's flash controller packages (`flash_phy_pkg`, `ast_pkg`,
`flash_ctrl_top_specific_pkg`). They are kept as upstream ships them. A SoC without flash
never compiles them: the soc-generator FPGA and ASIC file lists leave them out, and heddle
compiles only the filesets a SoC reaches (`lowrisc:prim_generic:flash` only for a flash
controller). Empty-module stubs that replaced them were removed with `vyges-overlays/`: they
would also have hidden the real model from a SoC that does use flash.
