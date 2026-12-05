# Firmware Reverse Engineering & Instruction Emulation

Prepare the stock JP files using the [Reproduction Guide](reproduce.md). Stock DISPLAY and MAIN run on separate CPUs with distinct memory layouts and responsibilities.

| Module | Local Input | Ghidra Language & Loader Settings |
| --- | --- | --- |
| DISPLAY V01-10 | `work/dec/display/display.bin` | `ARM:LE:32:Cortex`, Raw Binary base address `0`. Runtime address = `0x60400000 + file_offset`. |
| MAIN V01-13 | `work/dec/main-map.bin` | `RX:LE:32:RXv2`, Raw Binary base address `0xFFE80000` (or import `work/dec/main-map.srec`). |
| IFDSP V01-10 | `work/dec/FTX-1_IFDSP_V0110.SFL.bin` | Analyze Cortex-M33 and HiFi 4 separately (see [IFDSP Report](../work/an/report-ifdsp.md)). |

The MAIN analysis image is `1,572,864 B` (SHA-256 `90a746ccde24476170543c1c4da0649fe1582501b409a83c37ba3dac63d24eea`), with unmapped ROM gaps between S3 records padded with `0xFF`.

## Ghidra Environment

Uses [Ghidra 12.0](https://github.com/NationalSecurityAgency/ghidra/releases/tag/Ghidra_12.0_build), JDK 21, and PyGhidra 3.0.0. MAIN requires the [Ghidra-Rare RX processor module](https://github.com/aleph-void/Ghidra-Rare/tree/876253cfdf7ad03a265e50335ae8964f53d7a202/RX): copy the `RX` directory into `Ghidra/Processors/RX` and compile the SLEIGH language files using `support/sleigh -a Ghidra/Processors/RX/data/languages`.

~~~powershell
$ghidra = 'C:\path\to\ghidra_12.0_PUBLIC'
& $py -m pip install --no-index --find-links "$ghidra/Ghidra/Features/PyGhidra/pypkg/dist" pyghidra==3.0.0
New-Item -ItemType Directory -Force ghproj | Out-Null
$headless = @('-m', 'pyghidra.ghidra_launch', '-Xmx4G', '--install-dir', $ghidra,
              'ghidra.app.util.headless.AnalyzeHeadless', 'ghproj')
& $py @headless display -import work/dec/display/display.bin -loader BinaryLoader -loader-baseAddr 0 -processor 'ARM:LE:32:Cortex' -noanalysis
& $py @headless main -import work/dec/main-map.bin -loader BinaryLoader -loader-baseAddr 0xffe80000 -processor 'RX:LE:32:RXv2' -noanalysis
~~~

### Key Hook Points & Notes
- **DISPLAY `0x43AE8` (`0x60443AE8` runtime):** Pre-swap display draw hook. Inspect `patch/payload/ft8_menu.c` and `patch/payload/cw_panel.c` to see how Layer 5 back-buffer rendering and cleanup on modal popups work.
- **MAIN `patch/payload/ft8_main.c` & `ft8_main_hooks.S`:** Manages mode state, softkeys, and appends status bytes into common `0x20`, `0x60`, and `0x62` inter-CPU frames.
- **MAIN RXv2 Emulation Check:** Run `test_ft8_main_rx.py` via PyGhidra headless to validate USB/DATA-U PTT, timers, power reporting, button dispatch, and SWR exclusion (`PASS: USB/DATA-U PTT, timers, power, button dispatch, close revision and SWR exclusion`).