# Bench tools

The estate's tools for driving devices over USB, the implementation of
[INFRA-BENCH-001](../infrastructure/INFRA-BENCH-001.md). Moved here from the GPS
logger's `tools/` folder (jasonshelley/gps-logger), unchanged for now.

| Tool | What it does |
|---|---|
| `console.py` | Finds a device by its USB ID, waits for its boot banner, sends console commands and prints the replies. `--watch` and `--every` keep watching and repeat a command |
| `screenshot.py` | Asks a device's console for its screen and saves it as a PNG |

Run them with PlatformIO's Python, which has pyserial:

```powershell
C:\pio\venv\Scripts\python.exe <path to rsquared>\estate\bench\console.py status
```

## Device-specific parts, to separate out

The tools still carry the GPS logger's details. To serve any device, these
should become a per-device profile that each project provides:

- the USB vendor ID used to find the device (Espressif)
- the boot banner to wait for (`Ready.`)
- the screen size and pixel format (172 × 320)
- example commands in the help text
