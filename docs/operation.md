# Yaesu FTX-1 Patched Firmware Operation Guide

Applies to the locally built **DISPLAY V01-10 + MAIN V01-13** combined firmware, including standalone on-radio FT8 RX/TX, CW Morse decoding, and SWR scanning. See the [Reproduction Guide](reproduce.md) for firmware files, base packages, SHA-256 hashes, and recovery instructions. This build has passed boot, button, and RX/TX simulation regressions; real-hardware flashing and RF performance still require on-air verification.

## 1. Enabling the Three Features

1. Flash the paired DISPLAY and MAIN images generated in the reproduction guide, reboot, and return to the normal VFO main screen.
2. Short-press **[FUNC]** to open the modified settings menu and navigate to **DISPLAY SETTING → BUTTON SETUP** (referred to as `DISPLAY SETTINGS` in some documentation).
3. Select a slot, such as `PAGE 1-1`. Press **[FUNC]** or tap the entry to edit, turn **[FUNC]** or tap **< / >** next to the value to find the desired function name, and press **[FUNC]** to confirm. `SWR SCAN`, `FT8`, and `CW_DEC` are located at the end of the candidate list. Assign each of the three features to a slot.
4. Press the hardware **[BACK]** button to return to the main screen. Tap the fixed **PAGE** softkey on the bottom bar to cycle through pages 1–4 and locate your three assigned softkeys.

| Assignable Softkey | Typical Starting State | What Appears Upon Activation |
| --- | --- | --- |
| `FT8` | VFO tuned to an FT8 frequency, typically in `DATA-U` or `USB` | Dual-column `FT8 DECODE` view and dedicated FT8 bottom softkey bar |
| `CW_DEC` | Normal VFO main screen, active receiver set to `CW-U` or `CW-L` | Three-line scrolling decode banner above the stock bottom softkey bar |
| `SWR SCAN` | Single-VFO display, VFO mode, RX state, `TUNER OFF` | SWR sweep graph area and `BW / START / STOP / EXIT` bottom softkey bar |

Each page has 5 configurable slots (`PAGE 1-1` through `PAGE 4-5`, 20 slots total). The first digit is the page number; the second digit is the slot position counting from the right of the fixed `PAGE` button. Assigning a feature replaces the original shortcut in that slot, and the configuration is saved by the radio.

Only one of the three features is displayed at a time. While `CW_DEC` is active, the original bottom softkey bar remains visible underneath, allowing direct switching to `FT8` or `SWR SCAN`. `FT8` and `SWR SCAN` replace the bottom bar; use their `BACK` or `EXIT` softkeys to return to the main screen before selecting another feature.

## 2. FT8

### Verifying Reception First
1. On the normal VFO main screen, select `USB` or `DATA-U`, tune to an FT8 frequency, and tap **FT8** on the bottom bar. Frequency and operating mode are still controlled via standard radio controls.
2. For receive-only testing, open **SETUP**, set **AUTO QSO** to **OFF**, and return to the decode screen. This switch defaults to **ON** at boot, meaning tapping an eligible CQ or directed message can trigger an automatic reply once TX parameters are ready.
3. Wait for one full 15-second receive window and decode cycle (or one to two extra slots if you tuned in mid-slot). Standalone on-radio decoding works without a computer.

### Decode Screen & Bottom Bar
| UI Element | Usage |
| --- | --- |
| `00/30`, `15/45` | Left and right columns logging slots starting at 00/30s and 15/45s of each minute. `TX` in the header marks your selected transmit slot. |
| `RX #`, `AVG D` | Batch decode counter and average time offset (`DT`) relative to the slot boundary (`--` when no valid average is available yet). |
| `km`, `dB`, `Hz` | Estimated distance (requires both grids), SNR, and audio frequency offset of each decoded message. |
| Message row | Tapping a decoded row with a valid callsign selects the station and populates its signal report. When `AUTO QSO` is `ON`, eligible messages start an automated QSO. |
| `RARE / dB / km` | Cycles message sort order. Messages containing your callsign are prioritized; worked stations (from SD history) are sorted lower. |
| `PAGE n/m` | Cycles through decode pages (up to 3 messages per column per page). |
| `TX NEXT`, `STOP` | `TX NEXT` queues the previewed message for the next matching slot. `STOP` cancels queued TX, active TX, or running `AUTO QSO` while remaining in the FT8 view. |
| `SETUP`, `BACK` | `SETUP` opens settings. On-screen or hardware `BACK` steps back: Keyboard → Setup → Decode view → Main screen. Exiting FT8 terminates active auto-QSO or TX requests. |

### Pre-TX Checklist in SETUP
| Setting | Description & Operation |
| --- | --- |
| `MY CALL` | Your callsign (pre-filled from stock `MY CALL` if available; tap to edit). |
| `DX CALL` | Target station callsign for directed messages (populated by tapping a decode row or entered manually). |
| `GRID` | Your 4- or 6-character Maidenhead grid locator. Valid GPS fixes take priority; falls back to manual grid if GPS lock is lost. |
| `TX Hz` | Transmit audio offset (200–2800 Hz, default 1000 Hz), locked per TX request. |
| `TIME OFFSET` | Local FT8 slot offset in seconds (−7.5 to +7.5). Must be opened and confirmed once before first TX (even if set to `0`). Positive delays TX; negative advances TX. |
| `TX SLOT` | Tap to toggle `00/30` vs. `15/45` (choose the opposite column when answering a station). Press `STOP` before changing during active TX/queue. |
| `DATE/TIME` / `GPS TIME` | Slot timing relies on the radio clock. `DATE/TIME` edits local time (`YYYYMMDDHHMMSS`); displays `GPS TIME` when GPS auto-sync is enabled. |
| `SET … W` | TX power reported by MAIN (`SET --` if unavailable). Adjust power using the radio's normal `RF POWER` control. |

Tap the keyboard confirmation key to commit, or **BACK** to cancel. Re-verify `TIME OFFSET` and `TX SLOT` after rebooting. Confirm mode (`USB` or `DATA-U`), frequency, and power before enabling TX.

### Manual, Auto, and Full-Auto QSO Modes
- **Manual TX:** Set `AUTO QSO` to `OFF`. Select a target station or fill required fields. Tap the message selector in the lower-right of `SETUP` to cycle `TX1` (Grid), `TX2` (Report), `TX3` (R+Report), `TX4` (RRR), `TX5` (73), `TX6` (CQ), or tap `FREE` for up to 13 characters of free text. Verify preview and slot, then tap `TX NEXT` (`ARMED` countdown → `TX` → returns to `RX`).
- **AUTO QSO:** Set to `ON`, choose your TX slot, return to the decode view, and tap a newly decoded CQ or a message addressed to you. The firmware sequences replies automatically (`WAIT REPLY` while waiting). `QSO RETRIES` sets extra retries per step (0–99, default 5). Press `STOP` anytime to abort.
- **FULL AUTO:** Verify callsign, grid, clock, TX slot, and audio offset, and insert a writable SD card. In `SETUP`, tap the `FULL AUTO` row (`START`). The firmware calls CQ on your chosen slot, queues valid replies, checks SD QSO history, and works stations sequentially (`QSO` = completed, `Q` = queued, `CQ` = remaining CQ rounds; `CQ ROUNDS` 1–99, default 3, `-1` for continuous). Stop via `END AUTO`, `STOP`, or exiting FT8.

Completed standard QSOs are appended in ADIF format to `FTX-1/FT8LOG.ADI` on the SD card. `RECENT QSOs (UTC)` on the right side of `SETUP` displays the last 6 logged QSOs.

| Status Message | Next Step |
| --- | --- |
| `SET TIME OFFSET` | Open `SETUP` and confirm a time offset value (explicitly submit `0` if clock is accurate). |
| `NO SLOT` | Check radio clock, `TIME OFFSET`, and selected slot before queuing TX. |
| `TX OFFLINE` / `TX FAULT` | Tap `STOP`, verify return to RX, check paired MAIN firmware, `USB / DATA-U` mode, and ensure no other PTT/recording/playback is active. |
| No decodes shown | Wait for a full 15s window and verify frequency, sideband, and audio passband. |

## 3. CW_DEC

1. On the normal VFO main screen, set the active receiver to **CW-U** or **CW-L** and tune to a clear Morse signal.
2. Tap **CW_DEC** on the bottom bar. A 3-line scrolling decode banner appears above the bottom softkeys while VFO tuning and stock softkeys remain active. The decoder targets the VFO's configured **CW PITCH** (use `ZIN` or `CW SPOT` to zero-beat).
3. Wait for tone and speed lock (12–45 WPM). Changing frequency, sideband, pitch, or transmitting flushes the partial character and re-acquires upon returning to RX.
4. Tap **CLOSE** on the right of the banner, press hardware **BACK**, or tap **CW_DEC** again to close.

| Indicator | Meaning & Action |
| --- | --- |
| `WAIT 600 R…` | Valid RX state; searching for steady dits/dahs (`600` = target pitch in Hz, `R` = captured frame count). |
| `20WPM 600 R…` | Estimated receive speed (20 WPM) locked at 600 Hz target pitch. |
| `CW-U/L` | No valid CW RX source (check if transmitting, VFO not in CW mode, or inside a menu/list). |
| `CW OFFLINE` | Decoder worker task not ready (if just exited FT8, wait for TX/RX handoff to complete). |
| `F… D… P… L…` | Pre-decode diagnostics (frame word count, channel detection, capture peak, target tone energy). |

## 4. SWR SCAN

### Setup & Start
1. Connect your antenna or a properly rated dummy load. Set the radio to **Single-VFO display**, **VFO mode**, and **RX**, with **TUNER OFF**. Disable `SPLIT`, `RIT`, `XIT`, and any TX offsets.
2. Tap **SWR SCAN** on the bottom bar. Turn the main VFO to set the center frequency and tap **BW** to cycle span width (changing center frequency or BW clears the previous trace).
3. Verify that both start and end frequencies of the span fall inside valid TX bands, then tap **START**. Sweeps 101 points from low to high frequency. **Opening the window only enters standby; RF is transmitted only after pressing START.** Scans in AM mode at 1 W (Field head) or 5 W (SPA-1).

| `BW` Full Span | Offset from Center | Step Size |
| --- | --- | ---: |
| 50 kHz (default) | −25 to +25 kHz | 500 Hz |
| 100 kHz | −50 to +50 kHz | 1 kHz |
| 500 kHz | −250 to +250 kHz | 5 kHz |
| 1 MHz | −500 to +500 kHz | 10 kHz |

### Reading the Graph, Stopping & Exiting
- **Graph:** Horizontal axis = frequency; vertical axis = SWR (`1` at bottom = best match). Pressing `START` again at the same center/BW updates the existing trace point-by-point.
- **STOP:** Aborts the sweep, preserves the trace, confirms RX, and restores original frequency, mode, and TX power.
- **EXIT / Hardware BACK:** Closes the window and restores main softkeys (if sweeping, stops TX first and closes once RX is confirmed).
- **Fault Handling:** Press `STOP` and watch the TX indicator; power off the radio if TX persists.

| Screen Error | Meaning & Action |
| --- | --- |
| `ERR2` | Operating conditions changed or TX conflict. Confirm RX and check PTT/tuner/scan state. |
| `ERR3`, `ERRP` | Invalid power/SWR reading or sample timeout. Check antenna port, cabling, and PA state. |
| `ERR6` | Out-of-band sweep boundary or invalid start prerequisites (check band edges, VFO, TUNER, offsets, PA). |
| `ERRH`, `ERRA` | Display not ready or point ACK timeout. Exit window and verify paired MAIN/DISPLAY firmware versions. |
| `ERRS`, `ERRX` | Session timeout (60s) or RX/settings restoration timeout. Confirm TX stopped and check conditions. |

## 5. Credits
**SWR SCAN and BUTTON SETUP are based on SQ9PD's `Yaesu-FTX-1-mod`** (commit `ee71225d`, upstream `MAIN V40 + DISPLAY V35`, targeting stock `MAIN V01-13 / DISPLAY V01-10`). This project adds `FT8` and `CW_DEC` softkey entries and mode switching on top of that framework.

