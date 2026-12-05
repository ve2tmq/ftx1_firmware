# Reproducing the Combined Build from Public Checkout

Baseline workflow uses Windows x64, PowerShell 7, and Python 3.11.9 (adaptable to Linux with native `zig` and `rx-elf-gcc`). Rebuilds the combined FT8 / CW_DEC / SWR SCAN DISPLAY and MAIN images from stock JP inputs, runs offline tests, and verifies output SHA-256 hashes. Run commands from the repository root.

## 1. Clone & Prepare Environment

Install Git, Python 3.11+, and a host C compiler (e.g., `w64devkit` on Windows or `build-essential` on Linux).

~~~powershell
git clone https://github.com/SernRounder/ftx1_rev.git
Set-Location ftx1_rev
$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
py -3.11 -m venv .venv
$py = (Resolve-Path '.venv/Scripts/python.exe').Path
& $py -m pip install -r requirements.txt

New-Item -ItemType Directory -Force work/tools,downloads | Out-Null
git clone https://github.com/kgoba/ft8_lib.git work/ft8_lib
git -C work/ft8_lib checkout --detach 9fec6ca39886edbf96f4f5e71edc76da5074e871
$ft8Patch = (Resolve-Path 'third_party/ft8_lib-ftx1.patch').Path
git -C work/ft8_lib apply --check $ft8Patch
git -C work/ft8_lib apply $ft8Patch
git clone https://github.com/Nikolay-Kha/ft710-internals.git work/tools/ft710-internals
git -C work/tools/ft710-internals checkout --detach c7b12bdb621109cbca6d4c2aa4334332421f74bf
git clone https://github.com/sq9pd/Yaesu-FTX-1-mod.git work/tools/Yaesu-FTX-1-mod
git -C work/tools/Yaesu-FTX-1-mod checkout --detach ee71225da9db6200a8098547f4f00b6caf438371
~~~

- Download [Zig 0.14.1](https://ziglang.org/download/0.14.1/) and extract to `work/tools/` (default expects `work/tools/zig-x86_64-windows-0.14.1/zig.exe`, or pass `--zig /path/to/zig` on Linux).
- Download [RX GCC 13.2.0](https://github.com/ckormanyos/gcc-rx-elf/releases/download/v13.2.0/gcc-13.2.0-rx-elf_x86_64-w64-mingw32.zip) (or use Linux `rx-elf-gcc`) and set `$rx` to its `bin` directory.

## 2. Prepare Stock Inputs

Place [Yaesu 2026-08-28 JP Firmware ZIP](https://connect.yaesu.com/indivisual/wp-content/uploads/2026/08/FTX-1_JPN_Firmware_Update_20260828.zip) into `downloads/`. The preparation script verifies SHA-256 hashes, unpacks DISPLAY, builds the MAIN memory map, and generates `patch/sq9pd_mod_data.json`.

~~~powershell
& $py -B scripts/prepare_inputs.py --zip downloads/FTX-1_JPN_Firmware_Update_20260828.zip
~~~

| Stock Input | SHA-256 |
| --- | --- |
| DISPLAY V01-10 | `962fda27ae2f0a0deedb039b868a545ef0f6736b686c266e19f231dbe3973bba` |
| MAIN V01-13 | `de02ce415b37ca6621ed0bac2f8e7bd63d45f3022a62868598950502ed033f5c` |
| IFDSP V01-10 (analysis) | `477afb2ae9f8d04ed5c7f1036eb7f84e23c98593edc9458db14be6351335f3e0` |
| Unpacked DISPLAY | `ba4a2fb2b1e7b00f3dd7353efd1548629caa339b77eab0900bed92204d57ceeb` |

## 3. Build DISPLAY and MAIN

~~~powershell
$out = 'outputs/ft8-cw-swr-fix'
$display = "$out/FTX-1_DISPLAY_V0110.SFL"
$main = "$out/FTX-1_MAIN_V0113.SFL"
$displayBuild = "$out/display-build"
$mainBuild = "$out/main-build"

& $py -B patch/build_ft8_menu.py --radio --tx-hooks --custom-modes --vfp-only --cw-debounce --build-dir $displayBuild -o $display
& $py -B patch/build_ft8_main.py --toolchain $rx --build-dir $mainBuild -o $main
Get-FileHash -Algorithm SHA256 -LiteralPath $display,$main | Format-List
~~~

| Local Output | Size (Bytes) | SHA-256 |
| --- | ---: | --- |
| `FTX-1_DISPLAY_V0110.SFL` | 2,949,688 | `d869e0799add342c250e530775feaa8c223e1931c3f325d4d348e5d9fac3a40a` |
| `FTX-1_MAIN_V0113.SFL` | 3,245,088 | `ff0ebd9b4e81b83a1b7818469831cc1caa0749b8b6a8be243587e6cbb36863c3` |

DISPLAY payloads use `10,904 / 10,970 B` (Stage 1) and `53,304 / 53,312 B` (Stage 2). MAIN payloads use `459 / 574 B` and `616 / 1,477 B`.

## 4. Offline Regression Tests

~~~powershell
# Host FT8 RX/TX and protocol tests
& $py -B patch/test_ft8_rx.py
& $py -B patch/test_ft8_tx.py

# MAIN diffs, RX objdump, and stock MAIN updater checks
& $py -B patch/test_sq9pd_main_integration.py --toolchain $rx
& $py -B patch/test_ft8_main_updater.py $main

# DISPLAY audio DMA, UI controls, full boot, and scheduler tests
& $py -B patch/test_ft8_radio_dma.py $display --build-dir $displayBuild
& $py -B patch/test_custom_modes.py $display --build-dir $displayBuild
& $py -B patch/vm/test_radio_boot.py $display --build-dir $displayBuild --replay --gaps
~~~

Download [WSJT-X sample 210703_133430.wav](https://downloads.sourceforge.net/project/wsjt/samples/FT8/210703_133430.wav) into `downloads/` (expected SHA-256: `9feb99c275770a6618538026da7decc6b09eb6cf63121e5168fa86dcdf00c2f5`) and run the windowed RX/TX/RX test:

~~~powershell
& $py -B patch/test_ft8_tx_rx_windows.py $display --build-dir $displayBuild --wav downloads/210703_133430.wav
~~~

To build and test the standalone CW decoder target separately:

~~~powershell
$cw = 'outputs/cw-local'
& $py -B patch/build_cw.py --build-dir "$cw/build" -o "$cw/FTX-1_DISPLAY_V0110.SFL"
& $py -B patch/test_cw.py "$cw/FTX-1_DISPLAY_V0110.SFL" --build-dir "$cw/build"
& $py -B patch/vm/test_cw_boot.py "$cw/FTX-1_DISPLAY_V0110.SFL" --build-dir "$cw/build"
~~~