---
id: INFRA-BENCH-001
version: 1
status: draft
owner: Jason (estate owner)
scope: any project with a device (RULE-TEST-001)
verified: bench self-check (see below)
---

# INFRA-BENCH-001 v1: The USB test bench

The test bench is a PC with the estate's devices connected by USB, and the
tools that let an automated test drive them. It's what RULE-TEST-001's test
interfaces are used through.

**Rationale:** Projects need to verify behaviour that only shows on a real
device. If each project built its own way of doing that, the ways would drift
apart. The bench is built once, owned by the estate, and its contract says what
a test can rely on. A project that needs more asks the estate to extend it
rather than building its own.

## What the bench provides

| Item | Contract |
|---|---|
| The PC | Windows, with PlatformIO's Python (and pyserial), Flutter and adb |
| Logger connection | Found by its Espressif USB ID, so a test doesn't depend on the COM port number |
| Logger console | Send commands and collect replies (`estate/bench/console.py`). Opening the port resets the board; the tool waits for the boot banner's "Ready." before sending |
| Logger screen | A pixel-exact PNG of the screen, 172 × 320 (`estate/bench/screenshot.py`) |
| Long runs | Keep watching output and repeat a command at an interval (`console.py --watch --every`) |
| Phone connection | adb with USB debugging; install and run the app (`flutter run`) |
| Both at once | The logger and the phone connected together, so the Bluetooth sync between them can be exercised end to end |

## Limits (what a test can't do yet)

| Limit | Effect | Request to the estate |
|---|---|---|
| Can't press buttons | Catch, undo, mode switch and power need a person | Inject button presses through the console |
| Can't feed GPS | Indoors the fix is poor; moves can't be produced on demand | Replay NMEA through the console or a second serial port |
| Opening the port resets the logger | A test can't connect to a logger mid-run without restarting it | Keep the port open for a whole test |
| USB powers the devices | Battery and auto-off behaviour aren't representative | A switchable USB supply, or a separate power bench |
| No automated app tests on the phone | App behaviour on the device is checked by hand | Flutter integration tests run on the phone over adb |

**Always:** a test that runs on the bench can be re-run with the same command
and the same starting state.
**Never:** a bench test depends on which COM port Windows assigned.

**Bench self-check:** `console.py status` returns a status block, and
`screenshot.py` saves a 172 × 320 image, with the logger plugged in.

## Where the tools live

The bench's tools are estate-owned and live in [`estate/bench/`](../bench/).
Projects use them; they don't keep their own copies. Until the device-specific
parts are separated out into per-device profiles (see the bench README), the
tools only know the GPS logger.
