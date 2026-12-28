---
description: "FocuZ troubleshooting for BJJCZ fiber lasers: USB connection and driver problems, a blocked Run, marking quality and placement, motion and axes, and licensing."
---

# Troubleshooting & FAQ

Common issues and how to resolve them. If something isn't here, see [Support](support.md).

## Connection

**The galvo controller isn't detected.**

- Check the USB cable and that the controller is powered.
- Open **Device ▸ Connection** and click **Refresh**.
- If it's plugged in but not listed, install the WinUSB driver with Zadig (USB ID `9588:9899`) — see
  [Installation & driver](getting-started/installation.md) or the
  [BJJCZ USB LMCV4 driver guide](https://lokahi.shop/pages/driver-installation).

**The FocuZ:grbl controller (motion/accessories) isn't responding.**

- Confirm it's connected; FocuZ detects it on connect. Jog/homing/accessory steps need it.
- Use the [Terminal](jog-terminal.md#terminal) to send a status query and confirm it replies.

## "Device not configured" / Run is blocked

Import a **`markcfg7`** in the [Device Setup Wizard](getting-started/first-run.md) — Run and Trace stay
blocked until the device is configured.

## Marking quality & placement

**Marks come out rotated or mirrored.** Check the galvo **X/Y assignment** and mirror toggles in
[Hardware & Device Setup](hardware-setup.md) (re-importing the correct `markcfg7` usually sets these).

**Shapes are round at center but distorted toward the edges.** That's distortion correction — load the
correct **`.cor`** for the lens or tune the manual values in
[Lenses, Corrections & Calibration](lenses-corrections.md).

**Marks are weak or out of focus.** Check power / speed / frequency, and set the lens **focal Z height**
(see [Lenses, Corrections & Calibration](lenses-corrections.md#focal-height-z-per-lens)).

**The mark is offset from where the part is.** Set the per-lens **WCS offset** or use **Calibration ▸
Offset** to drag-align it.

**Marks are the wrong size right after using EZCad2 or LightBurn.** Those programs load their own
correction table into the controller's memory, and it stays active until the controller powers off.
FocuZ loads its own correction state onto the controller every time it connects, replacing whatever a
previous program left there — so simply **reconnect in FocuZ** and mark. (If you go the other way —
FocuZ to EZCad2/LightBurn — power-cycle the controller first, or re-select the correction file there:
those programs don't always refresh the controller when settings change.)

**A 3D slice shows its outline but no fill, or the fill stops partway.** The mesh is probably not closed
there — a hole in the model, or doubled faces. FocuZ checks every STL/OBJ/3MF on import and offers to
repair it (see [Importing](importing.md)); whatever stays open is highlighted in orange on the design
canvas. Repair the model in your modeling tool and import it again, or use a STEP file, which is always a
true solid.

## Motion & axes

**An axis won't move / "alarm" after a limit hit.** The FocuZ:grbl controller loses an axis's homed status
on an alarm. Clear the alarm and **re-home** the axis (Motion window). Position confidence comes from homing —
see the [open-loop note](jog-terminal.md#manual-jogging).

**Air assist / vacuum won't switch.** These run off the controller's [accessory relays](jog-terminal.md#accessory-relays-air-vacuum-more).
Test the output from the **Terminal** first, and confirm the M-code matches how that relay is wired.

**The Terminal says "Command not sent".** FocuZ works in G54, in mm, and manages work offsets itself,
so commands that would change that are not sent — the line shows the reason. See
[Commands FocuZ doesn't send](jog-terminal.md#commands-focuz-doesnt-send). While a sequence is running
only `?` and `$G` are sent.

**"Z Homing Locked".** FocuZ requires Z to home **upward**, toward a limit switch mounted at the top
of travel. If the controller is set to home Z downward, type `$23Z=0` in the Terminal and home again.
Right after connecting, wait a moment — the controller's settings are still being read.

**"Controller Settings" warning on connect.** The controller has a setting FocuZ can't work with (Z
homing direction, or status reports without machine position / in inches). The message lists the
setting and the value to type in the Terminal.

**"Z work offset is not zero".** Home Z — every Z homing resets it.

**Jog or Home says "Sequence Running".** Both are locked while a sequence runs or is paused.

## Licensing

Activation or renewal trouble: see [Updates & Licensing](updates-licensing.md).

**After an update, Run or Trace says the license needs verifying.** Some updates change how licenses
are verified. Connect the computer to the internet once and click Run or Trace again; see
[After an update](updates-licensing.md#after-an-update-one-more-verification).

**"This version of FocuZ can no longer be licensed."** FocuZ 26.11 and earlier cannot activate, start
a trial or redeem a code from February 1, 2027. Update FocuZ (**Check for Updates** on the License
panel), then try again; your license carries over.
 A computer that can never
connect to the internet: see [Offline licensing and custom solutions](updates-licensing.md#offline-licensing-and-custom-solutions)
— email **info@lokahi.shop**.

## Getting more detail

FocuZ keeps a **log** (see [Reference](reference.md#file-settings-locations) for its location) — include it
when you contact [Support](support.md). Each time the laser board connects, the log names the board
(its name, version and serial number), the laser type and the ports assigned in **BJJCZ IO**. It also notes what started each run (the Run button or the
Start Marking input) and when a trace starts.

**FocuZ showed "Unexpected Error" or closed on its own.** The details are saved to **`crash.log`** in
`%AppData%\FocuZ` — send that file to [Support](support.md) along with what you were doing at the time. On the
"Unexpected Error" message, **Yes** keeps working and **No** closes FocuZ.

## Known issues

Confirmed problems we're working on are listed on GitHub as
[known issues](https://github.com/Lokahi-Shop/FocuZ/issues?q=label%3Aknown-bug), each with its cause, workarounds
and status.

**FocuZ takes 30–45 seconds to open.** A USB keyboard, mouse or RGB controller may have stopped responding.
Unplug it and plug it back in, or restart the PC. See
[the issue](https://github.com/Lokahi-Shop/FocuZ/issues/1) for details.
