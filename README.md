# BenchMaxx

**Hardware monitor, benchmark and PC simulator for Windows, macOS and Linux.**

BenchMaxx shows live readings from your computer (CPU, GPU, RAM, disks, temperatures and fans). It runs CPU, memory and disk tests, measures real FPS in games on Windows, and lets you build a virtual PC to estimate its performance.

- Works offline. No data leaves your computer.
- Nothing to install on Windows. Download, extract and open.
- Never makes up readings. Anything it can't measure is shown as **UNAVAILABLE**.
- Languages: Português, English, Español, Français, Deutsch, Русский, 中文, 日本語.

---

## Downloads

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `BenchMaxx-6.0-Windows.zip` |
| macOS 11 or newer (Intel and Apple Silicon) | `BenchMaxx-6.0-macOS.zip` |
| Linux x86-64 | `BenchMaxx-6.0-linux-amd64.tar.gz` |
| Linux ARM64 | `BenchMaxx-6.0-linux-arm64.tar.gz` |
| Source code (Go) | `BenchMaxx-6.0-src.zip` |

---

## Installation

### Windows

1. Download `BenchMaxx-6.0-Windows.zip`.
2. Right-click the file and choose **Extract All**, then pick a folder.
3. Open the folder and double-click **BenchMaxx.exe**.
4. If you see **"Windows protected your PC"**, click **More info**, then **Run anyway**. This appears because the program is not digitally signed.
5. *(Optional, recommended)* Right-click **BenchMaxx.exe** and choose **Run as administrator**, or use the **REOPEN AS ADMIN** button inside the app. This adds more sensors and enables real FPS measurement.

To uninstall, delete the folder.

### macOS

1. Download `BenchMaxx-6.0-macOS.zip` and double-click it to extract.
2. Drag **BenchMaxx.app** into your **Applications** folder.
3. Double-click **BenchMaxx.app**. The first time, macOS shows:
   *"Apple could not verify BenchMaxx is free of malware…"*
   Click **OK**, **not** "Move to Trash". This appears because the app is not notarized by Apple.
4. Open **System Settings → Privacy & Security**, scroll down to **Security** and click **Open Anyway** next to BenchMaxx. Confirm with **Open Anyway** and your Mac password. You only need to do this once.
   - On macOS 14 or older you can instead right-click the app and choose **Open → Open**.
   - Or run this once in Terminal instead:
     ```
     xattr -dr com.apple.quarantine /Applications/BenchMaxx.app
     ```
5. *(Optional)* For CPU temperature, fans, power and clock on **Intel Macs**, start it from Terminal with administrator rights:
   ```
   sudo /Applications/BenchMaxx.app/Contents/MacOS/BenchMaxx
   ```
   Apple Silicon Macs (M1–M4) do not give temperature or fan speed to programs, so those readings show as UNAVAILABLE.

To uninstall, drag **BenchMaxx.app** to the Trash.

### Linux

1. Download the file for your processor: `amd64` for most PCs, `arm64` for ARM devices.
2. Extract it and run the program:
   ```
   tar xzf BenchMaxx-6.0-linux-amd64.tar.gz
   cd BenchMaxx-linux-amd64
   ./benchmaxx
   ```
3. *(Optional)* Add BenchMaxx to your applications menu:
   ```
   ./install.sh
   ```
4. **Window:** if Chrome, Chromium, Edge or Brave is installed, BenchMaxx opens in its own window. Otherwise it opens in your default browser. Closing the window closes the program.
5. **Sensors:**
   - If temperature or fans don't show, install `lm-sensors` and run `sudo sensors-detect` once.
   - For CPU power readings, run with `sudo ./benchmaxx`.

To uninstall, delete the folder and `~/.local/share/applications/benchmaxx.desktop`.

---

## How to use

| Tab | What it does |
|---|---|
| **DASHBOARD** | Live sensors, per-core usage and clock, fans, tests and estimated FPS for popular games |
| **TESTS** | Detailed results: memory latency, each core, sustained load |
| **SYSTEM** | Computer, motherboard, BIOS, CPU, RAM (channels and speed), GPUs, disks and sensor diagnostics. Scroll with the mouse wheel. |
| **SIMULATOR** | Build a PC and see compatibility, power draw, PSU, CPU × GPU bottleneck and estimated FPS. **USE MY PC** copies your detected parts. |
| **COLORS** | Pick the accent color (wheel or HEX), see app info, open the data folder and save diagnostics |

**Tests**
- **QUICK TEST** (~1.5 min) and **FULL TEST** (~3.5 min). The full test also checks each core and the disk; it writes and then deletes 1 GB in the temp folder.
- Before testing, BenchMaxx waits for the PC to go idle. It warns you if a laptop is on battery or in power-saver mode.
- **5-MIN LOAD** keeps the CPU at 100% so you can watch temperature and clock drop.
- **SAVE REPORT** saves a `.txt` file to `Documents/BenchMaxx`.

**Real FPS (Windows only, no extra software)**
1. Open BenchMaxx as administrator.
2. Set **QUALITY** and **RESOLUTION** to match your game settings.
3. Click **MONITOR GAME**, play for 1–2 minutes, then click **STOP MONITOR**.

You get average FPS, 1% and 0.1% lows, stutters, and whether the CPU or the GPU was the limit. It works with DirectX 9, 10, 11 and 12. OpenGL and Vulkan games (such as Minecraft Java) are not measured.

**Alerts:** if a serious problem lasts a few seconds, its card is highlighted in the opposite color and the header shows an alert. Alerts cover:
- CPU close to its thermal limit, or GPU overheating;
- a stopped fan;
- a clock above the factory turbo (overclock);
- the CPU throttling under load;
- RAM almost full.

---

## Notes on sensors

- **CPU temperature on Windows:** Windows only lets signed kernel drivers read the exact sensor inside the CPU. BenchMaxx installs no drivers. It reads the firmware's ACPI thermal zone instead and flags it as **NOT RELIABLE** if the value stays frozen. Admin mode adds more sources. If LibreHardwareMonitor, HWiNFO or Core Temp is open, BenchMaxx uses it automatically; these are optional.
- **Fans (RPM):**
  - GPU fan on Windows, when the graphics driver reports it.
  - Laptop CPU fans on Acer, HP and Dell laptops, in admin mode.
  - All fans on Linux.
  - Intel Macs with sudo.
- **Estimates:** "est. FPS" and the simulator come from a performance table and are accurate to about ±25%. They are not measurements. Measuring real FPS calibrates the estimates.

---

## Files and privacy

- Reports and diagnostics: `Documents/BenchMaxx`
- Settings and error log (`erros.log`):
  - Windows: `%APPDATA%\BenchMaxx`
  - Linux: `~/.config/BenchMaxx`
  - macOS: `~/Library/Application Support/BenchMaxx`

To reset all settings, delete that folder.

BenchMaxx never connects to the internet.

---

## Found a bug?

Go to **COLORS → SAVE DIAGNOSTICS** and send the `.txt` file it creates, along with a short description of the problem.

The file contains your detected hardware, the state of each sensor and recent internal errors. It also includes the names of the programs using the most CPU. It does not contain passwords or personal files.

---

## Build from source

Requires Go 1.24 or newer, with no external dependencies.

```
# Windows
GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-s -w -H windowsgui" -o BenchMaxx.exe .

# Linux
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o benchmaxx .

# macOS (universal)
GOOS=darwin GOARCH=amd64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bm-x64 .
GOOS=darwin GOARCH=arm64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o bm-arm .
lipo -create bm-x64 bm-arm -output BenchMaxx
```
