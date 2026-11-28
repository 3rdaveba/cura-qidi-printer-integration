# Qidi Printer Integration for UltiMaker Cura 5.14+ (PyQt6)

An updated fork of [philltran/cura-qidi-printer-integration](https://github.com) patched to run cleanly on **UltiMaker Cura 5.14+** (Python 3.12 / PyQt 6.10+) across **macOS** and **Windows**.

This plugin brings native Wi-Fi / LAN printing, live bed & hotend telemetry, X/Y/Z jog controls, G-code console commands, remote power-off, and screen thumbnail generation for legacy Chitu-based Qidi printers (such as the **Qidi X-Max**, **X-Plus**, **X-Pro**, and **i-Mate S**) into modern UltiMaker Cura.

---

## What Was Fixed in This Release (v5.14.0)

* **Cura 5.14 Plugin API & Module Loading (`plugin.json`):** Updated `"api": 8`, removed the hard `"supported_sdk_versions": ["8.1.0"]` lock, and packaged the root folder as `QidiPrinterIntegration` (no hyphens or dots) so Cura's Python importer loads it without `AttributeError: 'NoneType' object has no attribute 'submodule_search_locations'`.
* **PyQt 6.10 Enum & Output Model Compatibility (`QidiPrintOutputDevice.py`):** Fixed `IndexError` when reading `ConnectionState`, mapped integer connection states (`0–4`) to UI status strings (`"Closed"`, `"Connecting"`, `"Connected"`), and wrapped `PrinterOutputModel` initialization to support Cura 5.14's updated constructor signature.
* **Thread-Safe UDP Networking (`QidiConnectionManager.py`):** Replaced main-thread-bound `QUdpSocket` calls inside worker threads with standard thread-safe Python `socket` (`AF_INET` / `SOCK_DGRAM`) datagrams. Supports both local subnet discovery and **manual IP connections over VPN / Tailscale subnet routers**.
* **Manual IP Reconnection (`QidiMachineConfig.py`, `QidiMachineConfig.qml`):** Replaced deprecated `globalContainerStackChanged.emit()` calls with direct plugin state refreshes and fixed `printerConnect()` skipping `setKey()` when reconnecting to a previously saved printer profile.

---

## Installation

### 1. Install the Plugin
1. Download **`QidiPrinterIntegration-5.14.0.zip`** from the [Releases](../../releases) page.
2. Quit **UltiMaker Cura** completely.
3. Extract the `.zip` file into your Cura `plugins` directory:
   * **macOS:** `~/Library/Application Support/cura/<cura-version>/plugins/`
   * **Windows:** `%APPDATA%\cura\<cura-version>\plugins\`
4. **Important:** Verify that the extracted folder is named **`QidiPrinterIntegration`** (with no version numbers or hyphens) and contains `plugin.json` directly inside it:
   ```text
   plugins/
   └── QidiPrinterIntegration/
       ├── plugin.json
       ├── __init__.py
       ├── QidiPrintPlugin.py
       └── ...
   ```

### 2. Set Up a Qidi Printer Profile (`"manufacturer": "Qidi"`)
The **QidiPrint** network button only appears for printer definitions whose `"manufacturer"` metadata is set to `"Qidi"` (it will stay hidden if you use a generic `"Custom FFF printer"` profile).

1. Place `qidi_xmax.def.json` (included in `sample_definitions/`) into your Cura `definitions` folder:
   * **macOS:** `~/Library/Application Support/cura/<cura-version>/definitions/qidi_xmax.def.json`
   * **Windows:** `%APPDATA%\cura\<cura-version>\definitions\qidi_xmax.def.json`
2. Launch **UltiMaker Cura**, go to **Settings -> Printer -> Add Printer -> Add a non-networked printer**, scroll down to **Qidi**, and select **Qidi X-Max**.
3. Open **Machine Settings**, set your build volume (`300 x 250 x 300 mm` for X-Max), verify **Extruder 1 -> Compatible material diameter** is **`1.75 mm`**, and paste the recommended Start/End G-code below.

### 3. Recommended Start & End G-code (Qidi X-Max)
Cura's `custom` base profile defaults to high acceleration/jerk (`3000 mm/s²` / `20 mm/s`), which can cause layer shifts on the X-Max's heavy direct-drive carriage. Including `M204 P500 T500` and `M205 X8 Y8` enforces QIDI Print's safe factory motion limits directly on the printer's mainboard.

**Start G-code:**
```gcode
M82
G28
M204 P500 T500
M205 X8 Y8
G0 X280 Y5 Z50 F3600
M190 S{material_bed_temperature_layer_0}
M109 S{material_print_temperature_layer_0}
G92 E-19
G0 Y5 Z0.36 F3600
G1 X20 E0 F2400
G92 E0
```

**End G-code:**
```gcode
M106 T-2 S0
M140 S0
M107
M104 S0
M140 S0
;Retract the filament
G92 E0
G1 E-3 F300
G28
M84
```

### 4. Connect Over Wi-Fi / LAN (or Tailscale)
1. Go to **Settings -> Printer -> Manage Printers**, select your **Qidi X-Max**, and click **QidiPrint**.
2. If your printer does not appear automatically via broadcast discovery (for example, if you are connecting across subnets or over **Tailscale**), click **Add**, enter a printer name (e.g., `X-Max`) and your printer's IP address (found on the printer touchscreen under **System -> Network**), and click **OK**.
3. Select your printer in the list and click **Connect**. **Status** will update to **`Connected`** and display your printer's firmware version.

---

## Troubleshooting

* **macOS Local Network Permission (macOS Sequoia / Sonoma):** If Cura cannot reach your printer's IP address, open **System Settings -> Privacy & Security -> Local Network** and make sure **UltiMaker Cura** is toggled **ON**.
* **macOS Gatekeeper Warning on First Send:** The first time you click **Print via QidiPrint**, macOS may flag `VC_compress_gcode_MAC` (Qidi's thumbnail compression binary). Open **System Settings -> Privacy & Security**, click **Allow Anyway**, and send your print again.
* **Direct-Drive Retraction Reminder:** Cura's `custom` base profile defaults to Bowden retraction (`5.0–6.5 mm`). For direct-drive Qidi extruders (like the X-Max), set **Retraction Distance** to **`0.6–1.2 mm`** and **Retraction Speed** to **`35–45 mm/s`** under **Print Settings -> Travel**.

---

## Credits
* Original plugin architecture and Chitu UDP protocol implementation by [Phill Tran](https://github.com).
* Updated for UltiMaker Cura 5.14+ and PyQt6.

