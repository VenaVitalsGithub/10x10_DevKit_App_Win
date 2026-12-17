# infineon-psoc-mutual-cap-gui

Live viewer for a **10×10 mutual-capacitance pressure sensor** read by a PSoC 4 CAPSENSE CSX scan: one CSX touchpad
widget, 10 Rx × 10 Tx = 100 sensors, 12-bit raw counts).

- Live 10×10 heatmap, center-of-pressure marker, total-signal trace and a per-cell trace (click a cell)
- Tare (baseline subtraction), polarity switch, transpose / flip to match how the sensor is mounted
- Full-rate CSV recording and replay — **Stop rec** opens the system Save-as dialog (cancel it and the file stays in `recordings/`)
- Sources: **serial** (KitProg USB-UART), **simulator** (no hardware), **replay**

Values are **raw ADC counts**, not pF — CAPSENSE CSX raw counts aren't calibrated to capacitance.

## Desktop app (no command line, no browser)

Double-click **Mutual-cap Viewer** (`.exe` on Windows, `.app` on macOS). It opens in its own window and does everything
the command-line version does; **Open playback window** opens the recording playback tool (`playback.py`).

1. Plug in the board. Its serial port is found and selected automatically (pick it from the list if it isn't).
2. **Start → leave the sensor unloaded → Tare → press.**

The app isn't code-signed, so the first launch on another computer may be blocked. Windows: *More info → Run anyway*.
macOS: *System Settings → Privacy & Security → Open Anyway*. 

- Sensor order on the wire is the CAPSENSE Configurator's: Rx-major (`Rx0_Tx0 … Rx0_Tx9, Rx1_Tx0 …`). The GUI shows
  rows = Tx, columns = Rx.
- The display refreshes at ~10 Hz; recording and the trace history use every frame.
- macOS opens non-standard baud rates (460800) on USB-CDC ports fine; it can't on a pseudo-terminal, which is why the
  serial test runs at 115200.
"# 10x10_DevKit_App_Win" 
