---
id: RULE-TEST-001
version: 1
status: draft
owner: Jason (estate owner)
scope: every device the estate builds firmware or an app for
verified: bench test (INFRA-BENCH-001), once per device type and on each release
links:
  depends_on: [INFRA-BENCH-001]
---

# RULE-TEST-001 v1: Every device can be tested over USB

Every device the estate builds software for can be identified, inspected and
restarted by an automated test over a USB cable, using the same build that is
released.

**Rationale:** The estate's devices run on their own, away from any computer,
so most of what they do can't be seen by a unit test on the PC. Without a test
interface, checking them falls back to a person watching the device, which is
slow, rarely repeated and easy to skip. A test interface on every device turns
those checks into bench tests that anyone, or Claude, can re-run.

The minimum a device must offer over USB:

| Capability | What a test can do | GPS logger (today) | Phone app (today) |
|---|---|---|---|
| Identify | Read the build's version | `status` (firmware commit) | adb: installed version |
| Inspect state | Read what the device is doing now | `status` | **not yet** |
| Read stored data | Read what the device has saved | `ls`, `cat`, `tail` | adb: app data (debug builds only) |
| Capture the screen | Get the screen as an image | `screenshot` | adb: `screencap` |
| Restart | Put the device in a known starting state | opening the port resets the board | adb: stop and start the app |

A project's requirements may add to this list (tightening), for example
injecting button presses or simulated GPS. A device that can't offer one of the
minimum capabilities needs a recorded exception.

**Always:** the build under test is the build that is released.
**Always:** a command that deletes data asks for an explicit confirmation as a
separate step.
**Never:** the device needs USB connected to run normally.

**Accepted limits:** a device on USB is powered by USB, so battery and power
behaviour can't be judged on the bench.
