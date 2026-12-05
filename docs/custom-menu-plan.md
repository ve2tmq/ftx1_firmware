# FTX-1 Custom Shortcut Menu Modification Plan

Firmware has been rolled back to the stock bottom bar. Below is the design and implementation record of two custom bottom-bar experiments.

## Goals & Reference
Replace the six softkeys below the main spectrum screen with configurable shortcuts to stock menu items, displaying each item's name and current value and opening its adjustment view on tap.
- **Layout:** Single-page 6-slot design (or 3-page 15-slot variant with `PAGE` in slot 0). Long-pressing `FUNC` opens `PAGE 1/3 SSB`, `PAGE 2/3 CW`, and `PAGE 3/3 FM/C4FM`. Custom shortcuts can assign any item from these three pages or settings menus to slots 1–6. `MODE → CUSTM` remains the entry point for FT8/CW.
- **DISPLAY V01-10 Touch Zones:** Six bottom softkey zones start at `y=420`, each `133×60` pixels. Rendering and hit-testing share a unified slot table active only on the main spectrum view.
- **Persistence:** Stored on the SD card in `FTX-1/SOFTKEY.BIN` (format version `0x51` for 6-slot, `0x52` for 3-page 15-slot), falling back to the stock bottom bar if missing or corrupted.
- **Memory Footprint:** Combined build (`--radio --tx-hooks --custom-modes --vfp-only --cw-debounce --shortcuts`) uses `10,964 / 10,970 B` in Stage 1 and `53,300 / 53,312 B` in Stage 2.