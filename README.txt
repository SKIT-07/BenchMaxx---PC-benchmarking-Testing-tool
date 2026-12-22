BENCHMAXX 5.0 — hardware monitor, benchmark and PC simulator
Windows 10/11 · Linux · macOS
português, English, español, français, Deutsch, русский, 中文, 日本語
===================================================================
Nothing to install and no internet use. Everything stays on your computer.

HOW TO OPEN
Windows
  1. Extract the .zip to a folder and double-click BenchMaxx.exe.
  2. If "Windows protected your PC" appears: "More info" > "Run anyway"
     (the program is not digitally signed).
  3. For more sensors: right-click > Run as administrator.
Linux (x86-64 or ARM64)
  1. Extract the .tar.gz and run ./benchmaxx (or ./install.sh to add a
     shortcut to the applications menu).
  2. The window uses Chrome, Chromium, Edge or Brave if one is installed
     (its own window, no address bar). Otherwise it opens in the default
     browser. Closing the window quits the program.
  3. Temperature and fans come from the kernel (hwmon). If they don't show,
     install lm-sensors and run "sudo sensors-detect" once.
macOS (Intel and Apple Silicon, 11 or newer)
  1. Extract the .zip and drag BenchMaxx.app to Applications.
  2. First time: right-click (or Control-click) > Open > Open
     (the app is not signed by Apple).
  3. Temperature, fans and clock on a Mac need administrator rights.
     In Terminal: sudo /Applications/BenchMaxx.app/Contents/MacOS/BenchMaxx
  4. On Apple Silicon Macs (M1/M2/M3/M4) Apple does not expose temperature or
     fan RPM to programs; it shows UNAVAILABLE.

LANGUAGE
EN ▼ button at the top. Changes instantly and is saved. The first time, the
program follows the system language.

TABS
- DASHBOARD: live sensors, per-core usage and clock, fans, tests and games.
- TESTS: detailed results, memory latency, each core, sustained load.
- SYSTEM: computer, motherboard, BIOS, CPU, RAM, graphics cards, drives, live
  activity, processes and sensor diagnostics.
- SIMULATOR: build a PC and see compatibility, power, PSU, CPU × GPU
  bottleneck and estimated FPS. USE MY PC copies the detected parts.
- COLORS: secondary color (wheel, brightness or HEX). The primary color is
  fixed: black in dark mode, white in light mode. Buttons invert on hover.

ALERTS
When a reading shows a serious problem and stays that way for a few seconds,
the card is highlighted in the OPPOSITE color of the secondary color and the
header shows "ALERT ON DASHBOARD":
- CPU at 90 °C or more, GPU at 87 °C or more;
- fan stopped (0 RPM after spinning) with the CPU above 75 °C;
- clock above 6.3 GHz (above any current factory turbo: extreme overclock or
  a wrong reading);
- clock below half of base while the CPU is under load (throttling);
- RAM 95% full; NVIDIA GPU limited by temperature or power.
The program has no per-model turbo table, so moderate overclocks are not
flagged.

SENSORS
- CPU usage (total and per core), clock, RAM, disk, processes and battery:
  all systems.
- CPU TEMPERATURE AND FANS (RPM)
  Windows: Windows does not give this data to normal programs. For a correct
  reading, download LibreHardwareMonitor (free,
  github.com/LibreHardwareMonitor/LibreHardwareMonitor), run it as
  administrator and leave it open (it can be minimized). BenchMaxx reads the
  CPU package temperature and fan RPM from it automatically. Without it, the
  ACPI thermal zone is used when present (less accurate), or UNAVAILABLE.
  Linux: kernel coretemp/k10temp and fan*_input sensors.
  Intel macOS: powermetrics (needs sudo). Apple Silicon: unavailable.
- NVIDIA GPU (nvidia-smi): temperature, clock, power, throttling and fan in %
  (the driver does not report RPM).
  AMD GPU on Linux: usage, temperature, VRAM and clock. Others: usage and
  VRAM on Windows.
The program never makes up a reading: anything not measured shows as
UNAVAILABLE.

TESTS
- QUICK TEST (~1.5 min) and FULL TEST (~3.5 min). The full test checks each
  core and the uncached disk (writes and deletes 1 GB in the temp folder).
- Each measurement is repeated 2–3 times; the median counts, with a 95% margin.
- 5-MIN LOAD: CPU at 100% to watch temperature and clock drop.
- SAVE REPORT: writes a .txt in the chosen language.

REAL FPS (Windows only) — PresentMon, a free Intel tool
1. Download "PresentMon-2.x.x-x64.exe" from
   github.com/GameTechDev/PresentMon/releases and put it in the same folder as
   BenchMaxx.exe.
2. Run BenchMaxx as administrator.
3. Set QUALITY and RESOLUTION to match the game, click MONITOR GAME, play for
   1–2 minutes and click STOP MONITOR.
Result: average FPS, 1% and 0.1% lows and stutters, frame by frame. Measured
FPS calibrates the estimates for the other games.

ABOUT THE ESTIMATES
"est. FPS" and the simulator use a parts performance table (±25%). They are
not measurements.

SAVED FILES (theme, language, color and measured FPS)
Windows %APPDATA%\BenchMaxx · Linux ~/.config/BenchMaxx ·
macOS ~/Library/Application Support/BenchMaxx. Delete the folder to reset.
