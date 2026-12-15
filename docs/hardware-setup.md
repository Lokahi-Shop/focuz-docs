---
description: "Connect FocuZ to a BJJCZ fiber laser: Device Setup Wizard, laser setup and timing, power map, digital I/O, rotary, and backing up your settings."
---

# Hardware & Device Setup

This page covers connecting to the controller and the device-level settings under the **Device** menu. If
you're setting up for the first time, start with [First-run setup](getting-started/first-run.md); this page
is the deeper reference.

!!! note "Device vs. lens settings"
    **Device** settings (here) describe the controller and galvo head — axis mapping, laser timing,
    frequency range. **Lens** settings (field size, correction, focal Z) are per-lens and live in
    [Lenses, Corrections & Calibration](lenses-corrections.md).

!!! note "Locked while a sequence runs"
    Everything under the **Device** menu is grayed out while a sequence is running or paused, and
    comes back when it finishes or is cancelled. If the Connection or BJJCZ IO card is open when you
    press **Run**, it closes first (unsaved BJJCZ IO changes stop the run until you save or discard
    them).

    If a red-light **trace** is running (no sequence), opening a Device item stops the trace first —
    except **Lens Corrections**, which opens with the trace still showing so you can watch your
    changes in it (see [Lenses, Corrections & Calibration](lenses-corrections.md)). Press **Trace**
    again afterwards to restart it.

## Connecting (Device ▸ Connection)

1. Open **Device ▸ Connection**, or click the **plug button** on the menu bar, just left of **Preview**. The plug is
   green while the laser is connected.
2. Pick your controller from the device list and click **Connect**.
3. When connected, FocuZ shows the **firmware version** and **serial number** and a green status
   indicator; the current lens and correction-file status are also shown.
4. **Refresh** re-scans USB. **Install Driver** appears when a controller is plugged in but has no WinUSB
   driver — see [Installation & driver](getting-started/installation.md).

FocuZ connects to the controller on its own: at startup, when the board is powered on or plugged in after FocuZ,
and again after a power cycle or an unplugged cable. If the connection drops during a run or trace, the run stops
and FocuZ reconnects when the board is back — press **Run** or **Trace** again. The controller must be connected to
**Trace** or **Run**.

## Device Setup Wizard (Device ▸ Device Setup Wizard)

The one-page setup — `markcfg7` import on top, lens setup below. It's the fastest way to a working
configuration and is covered in [First-run setup](getting-started/first-run.md). Importing a
`markcfg7` is what marks the device **configured** and unlocks Run/Trace.

Your `markcfg7` lives in EZCad2's **plug** folder. That one import configures **everything device-wide**:
laser settings, rotary axis, red light, power map, and I/O port assignments. If you'd rather bring in
just one of those, each has its own **Import markcfg7** button on its own panel in the **Device** menu.

**Lens settings are always imported separately, per lens** — field size, correction, and work offset
belong to the lens, not the machine, so they're set in [Corrections](lenses-corrections.md) for whichever
lens you're configuring.

!!! note "Two things an import never changes"
    Rotary settings **merge** — only the axis values in the file are applied, so your mode, roller size
    and split defaults survive. And I/O is never switched **on** by an import: assignments come across,
    but you still have to enable I/O yourself, because `markcfg7` files often name a start-marking port.

!!! note "Fiber lasers"
    FocuZ currently supports **fiber** lasers. When you import a `markcfg7`, FocuZ reads the laser type
    from it and shows it in the device summary. A fiber profile configures the device as usual. A CO2,
    YAG, or SPI profile is **saved**, but marking and tracing stay disabled for that laser type — so you
    can set up and explore, just not mark. Support for more laser types will come as they're verified.

## Laser Setup (Device ▸ Laser Setup)

The full device configuration screen, on two tabs. **Laser** holds **Configuration** (what the machine is)
and **Timing Defaults** (this machine's default delay and jump values). **Axis** holds the motorized-axis
settings: Enable X / Y / Z and the positioning mode a run leaves the motion controller in (Absolute, G90, is the
default and the recommended choice).

!!! note "Save or Cancel"
    Nothing you change here is kept until you press **Save** — not the boxes, the galvo and mirror choices,
    the checkboxes, the Axis tab's settings or a markcfg7 import. **Cancel** (or Esc, or ✕) leaves
    everything as it was. Each box keeps to its range: type a value past it and it changes to the nearest
    limit when you press Enter or leave the box. A value you have typed shows **red until you press Enter or leave
    the box**, which takes it into the dialog (Save still writes it, Cancel still discards it). An **empty box stays red**, and **Save** stays unavailable
    until it is filled — as it does while a **Max** is not above its **Min**.

    | Box | Range |
    |---|---|
    | Speed Min / Max | 0.1 – 100000 mm/s |
    | Freq Min / Max | 1 – 9999 kHz |
    | Curve Tolerance | 0.001 – 1 mm |
    | Closed Path Tolerance | 0 – 1 mm |
    | Contour Corner Angle | 0 – 180° (0 = off) |
    | Contour Corner Distance | 0.01 – 5 mm |
    | Open MO Delay | 0 – 10000 ms |
    | Delay On / Off / End / Polygon | 0 – 65535 µs |
    | Jump Speed | 1 – 20000 mm/s |
    | Jump Min / Max | 0 – 30000 µs — the settle after a jump: Min for the shortest jumps, Max from Jump Limit up |
    | Jump Limit | 0 – 1000 mm |

    The delay and jump boxes use the same ranges as a layer's **Custom** timings.

### Configuration

#### Importing the device profile

- **Import markcfg7** — loads device settings from your machine's `markcfg7`: laser type, galvo axis
  mapping, speed limits, red-light and power-map values. This is the recommended way to configure the
  device; manual entry is for fine-tuning. (Field size, field angle, and the work offset are **per-lens**
  and import separately in the lens Corrections dialog.)
- A `markcfg7` carries **no timing or tolerance values** — EZCad2 keeps delays per pen. So the import never
  changes your **Timing Defaults** or **path tolerances** on its own: if any of them differs from FocuZ's
  built-in defaults, it asks whether to **keep** yours (the default answer) or set the FocuZ defaults. The
  same question is asked by the Device Setup Wizard's import; a first-time setup has nothing to keep and is
  not asked.

#### Galvo axis assignment

- **Galvo 1 / Galvo 2 → X / Y** — which physical galvo drives which axis. This comes from `markcfg7`; only
  change it if your art marks transposed (rotated/mirrored axes).
- **Mirror** toggles per galvo — flip an axis direction if the mark is mirrored.

!!! tip "If marks come out rotated or mirrored"
    The fix is almost always the galvo X/Y assignment or a mirror toggle here. A re-import of the correct
    `markcfg7` usually sets these for you.

#### Speed and frequency limits

- **Speed (mm/s) Min / Max** — the slowest and fastest marking speed for your machine. Filled in from the
  `markcfg7` (its minimum and maximum speed) when you import; you can change them here.
- **Min / Max frequency (kHz)** — the allowed pulse-frequency range for your laser (1–9999). FocuZ clamps
  per-layer frequency to this range so you can't drive the laser outside spec. This is a capability
  range for the machine, which is why it lives in Configuration rather than Timing Defaults.
These are global limits: a layer's Speed and Frequency, the second values in [Variation](sequencer.md#variation),
the Settings Library and the [Test Grid](test-grid.md) are all held to them as you enter values. A value outside
them is changed to the nearest limit. **Q-Pulse** has no range here (a `markcfg7` has none either): it is
entered from 1 to 1000 ns everywhere, and the laser source applies its own limits within that. Whether it is
offered at all is the **Enable pulse width** switch under [Fiber pulse settings](#fiber-pulse-settings).

#### Path tolerances

- **Curve tolerance (mm)** — how far a curve is allowed to deviate from the line segments that
  approximate it. Smaller = smoother curves but more segments. It's measured at the artwork's **final
  size**, so resizing art doesn't change how smooth it marks. The default (0.01 mm) is well below a
  typical beam width; loosening it produces fewer points and faster marking.
- **Closed-path tolerance (mm)** — how close endpoints must be for a path to count as closed (affects
  fills).

#### Fiber pulse settings

- **Open MO delay** — delay after opening the laser's master oscillator before marking.
- **Enable pulse width** — whether your source has pulse-width control (MOPA on, non-MOPA off). With it off,
  FocuZ hides every Q-Pulse input: the layer and sublayer rows, Vary Q-Pulse, the Test Grid's Q-Pulse sweeps
  and the Settings Library's Q-Pulse fields (a template applied as a whole still brings its Q-Pulse with it). Nothing is changed or lost: each layer still marks with its stored Q-Pulse, as EZCad2 does with its box unticked; the value stays
  with its layer and comes back when you turn the switch on again, and a Test Grid sweep saved on Q-Pulse
  simply does not run while the switch is off. A `markcfg7` import sets the switch from the file.
- **Laser leak handle** — closes the master oscillator between jobs on lasers that need it.

### Timing Defaults

This machine's default **delay** (laser on/off, end, polygon corner) and **jump** (speed, min, max, limit)
values. They replace FocuZ's built-in timings: every layer and sublayer whose Timing Mode is **Device** uses
them at mark time, and a layer in **Custom** timing mode keeps its own eight values instead, whatever the
defaults become (see [Timings](sequencer.md#timings)). These values are yours to tune for mark quality — a
`markcfg7` has none, and an import asks before touching them.

### Polygon delay on Contour fills: corners only

The laser controller waits the **Polygon** delay at every point of a path, not only at sharp corners. A Contour
ring has as many points as the outline it was built from, so on traced or stair-stepped art (a scan, a model's
outline) some stretches hold many points per millimeter and others almost none. The stretches with more points got
more laser time, and the mark came out deeper there.

On **Contour** rings FocuZ therefore sends the polygon delay **only at corners**. Along the rest of the ring the
delay is 0, so every millimeter of a ring gets the same laser time whatever the art's point spacing. Two boxes in
**Device ▸ Laser Setup ▸ Configuration** decide what a corner is:

- **Contour Corner Angle (°)** — default **30**. A point is a corner when the path turns by this angle or more.
  **0** switches the feature off: the polygon delay is applied at every point, as in earlier versions.
- **Contour Corner Dist. (mm)** — default **0.1**. The turn is measured between the direction of the path over this
  distance before the point and over this distance after it — not at the point itself — so the small steps of a
  traced outline read as the curve they stand for. A curve tighter than about twice this distance counts as a
  corner.

It applies to:

- the rings of a **Contour** fill (2D layers and 3D Slice layers), in both Rings and Continuous style;
- a [cut band](cut-band.md) filled with **Contour**: its rings and its two edge outlines.

It does not apply to line fills, to the outlines of your art, or to rotary and 2D Grid marking — those keep the
polygon delay at every point. Only the polygon delay changes: laser on / off, end and jump delays, speed, power and
frequency are sent as before, and the corner value is the layer's own Polygon delay (its Custom timing, or the
Timing Default).

!!! warning "Contour settings found with an earlier version need a new test"
    With the delay at corners only, a Contour ring gets less laser time per pass than before — on dense art, several
    times less — and a pass is that much quicker. A depth or cut-through setting you found earlier will mark
    shallower. Run a new test and expect to need more passes or a lower speed. To keep the earlier behavior, set
    **Contour Corner Angle** to **0**.

The Sequencer's time estimate follows the setting, and the log line *Polygon delay at corners only* reports how
many corners each pass found.

## Power Map (Device ▸ Power Map)

A curve that maps **requested power → actual output power** at 0 %, 10 %, … 100 %. Use it to linearize a
laser whose output isn't proportional to the set percentage, or to cap output. **Linear** resets to a 1:1
map; **Reset** restores defaults.

## Digital I/O (Device ▸ BJJCZ IO)

If your machine has external wiring — a start footswitch, a door interlock, a stack light, a PLC —
this is where you tell FocuZ which controller port each signal uses. Ports are numbered **0–15**, and
**NULL** means "not connected". Each signal also has a **HIGH / LOW** button setting the level at
which it counts as active.

Nothing here takes effect until you tick **Enable I/O** and press **Save**, so a machine with no
external wiring is unaffected. **Import markcfg7** copies the assignments out of an existing EZCad2
configuration. **Cancel** closes the card without keeping any change (the next time you open it, it shows the
saved settings).

**Outputs** FocuZ drives:

- **Marking IO** — active while a job is marking (released as soon as it finishes). The Test Grid and the Z Focal
  Distance test drive it — and the finish pulse below — like every other mark.
- **Red Light Pointer** — active while the red pointer or a trace is running.
- **Laser Ready / Laser Power** — reserved for machines that expect those lines.

**Inputs** FocuZ watches, each with its own behavior:

- **Start Mark** — starts the sequence. With **Pulse Mode** ticked, one press runs one job; unticked,
  it keeps re-running while the signal is held. Releasing never cancels a job in progress.
- **Laser Ready** — checked once, when a job starts. If the laser isn't ready the run is blocked with
  a message; it is not re-checked while marking.
- **Door** and the **Stop Mark** bits (0–7) — watched **while marking only**. If one trips, the job
  stops immediately and shows the message you set for it. A stopped job does not resume — restarting
  marks from the beginning.

!!! warning "A held signal never starts a job on its own"
    FocuZ only starts on a *change* from inactive to active. If a start input is already active when
    FocuZ launches or reconnects — a stuck switch, for example — nothing happens until it is released
    and pressed again. Outputs are also driven back to their idle state when a run ends and when
    FocuZ closes, so nothing is left switched on.

## Rotary

Rotary-axis configuration lives under **Device ▸ Rotary Setup** and is covered in
[Rotary Marking](rotary.md).

## Backing up and moving your setup (Device ▸ Export / Import All Settings)

**Export All Settings…** saves every device setting and preference into one `.focuzsettings` file —
Laser Setup, timings, lens corrections, lens names and focal heights, Rotary Setup, Trace Settings,
BJJCZ IO, Power Map, Test Grid defaults and your Preferences — plus a copy of each lens's `.cor` file.
Your license, recent files, the Library and your projects are not included — nor the update-check choice
(License ▸ Software Updates), which stays as it is on each computer.

**Import All Settings…** replaces all of those with the ones in a file. FocuZ shows where and when the
file was made, warns that everything will be overwritten, and that a **restart is required**. On
**OK** it backs up your current settings first (`%AppData%\FocuZ\backups`, a file you can import
to go back), then closes and reopens with the imported settings. Each lens is linked to its `.cor`
at the same path as before; if a `.cor` file isn't there on this PC, FocuZ asks whether to put the
saved copy back at that location.

## See also

- [Lenses, Corrections & Calibration](lenses-corrections.md) — per-lens field size, correction, focal Z.
- [Motion, Homing & Terminal](jog-terminal.md) — homing and axis control.
- [Troubleshooting & FAQ](troubleshooting.md) — controller-not-found, driver issues.
