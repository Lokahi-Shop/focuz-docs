# Marking & Tracing

How to preview a job with the red-light **Trace** and run it with the laser.

!!! danger "Laser safety"
    Wear rated laser glasses, keep interlocks in place, and **Trace before you Run**. You are responsible
    for safe operation.

## Trace (red-light preview)

**Trace** runs the job's motion with the **laser off**, using the red guide beam so you can confirm
placement and size on the part before firing. Pick a mode from the Trace dropdown:

| Mode | Previews |
|---|---|
| **Full** | The whole job, step by step. |
| **Single Layer** | The whole job once: every layer and its mark and cut sublayers, with no repeats. |
| **Perimeter** | The outline of the marked area. |
| **Hull** | The convex hull (outer boundary) of the marked area. |
| **Area** | A filled sweep of the marked area's extents. |

**Perimeter**, **Hull** and **Area** show the **whole job at once**: every action is traced together in one pass,
for the time set for that mode. Hull draws the hull of every shape of every action; Perimeter draws one outline
around everything; Area draws one box around everything (kept inside the lens field). **Full** and **Single Layer**
go through the actions one after another, as the job does. A [disabled action](sequencer.md) is left out of every
mode. If one action can't be traced as it is — a blank or out-of-range box, missing rotary values — Trace says so
and traces nothing, so the outline you see never has an action missing.

Every mode includes **cut sublayers**: the trace draws the cut band itself, so a band that reaches past the perimeter shows its full extent. Jog sublayers move an axis and have nothing to trace.

Start Trace, confirm on the part, then stop it. Trace needs the controller connected.

### Tracing a rotary job

On a rotary action the trace follows the **splits**, not the flat artwork:

- **Full** traces split by split, rotating between them just like the mark, with every repeat in place:
  passes, sublayers (including a Mark sublayer under its own settings), run-every-N, and every
  group and Rotary-panel repeat in revolution order. It is a dry run of the job, so a long job takes as long to
  trace as it does to mark.
- **Single Layer** is the stripped-down version of Full: everything is there, nothing is repeated.
- **Perimeter** and **Hull** combine every split into one and trace it **where the part already
  sits, without rotating**, so you can align a part and check it without losing that alignment.
  Perimeter is the outline of everything the splits mark, Hull is the convex hull of it.
- **Area** ignores the splits altogether: it traces the whole design's footprint as one flat
  rectangle, exactly as on a flat job, without rotating. A design that wraps further than the lens
  field reaches is clipped to the field.

Full and Single Layer always return the rotary to zero when they finish or are stopped. If the rotary can't
make a move during a trace, the trace ends there with a message instead of showing the later splits at the wrong
angle.

## Running a job

Press **Run** to execute the sequence top to bottom. While running, **Run** becomes **Pause** — you can
**Pause / Resume** or **Cancel**. The button responds to a mouse click only — Space or Enter never presses it,
so a stray key can't start a run or bring up the pause prompt.

- **Device must be configured** (a `markcfg7` imported) or Run is blocked — see
  [First-run setup](getting-started/first-run.md).
- If an axis that needs homing isn't homed, a prompt offers to **home + run** or **run anyway** (see below).
- A **safety confirmation** is the last step before the laser fires. Click **Run Sequence** to go ahead, or
  press **Esc** (or close the window) to cancel. It deliberately doesn't accept **Enter** — starting a job
  takes a click, so a stray keypress can't fire the laser.

### Galvo + FocuZ:grbl coordination

A job can mix galvo marking with [FocuZ:grbl](jog-terminal.md) motion and accessory steps — for example:
jog an axis into place, switch on **air assist**, mark, then switch it off. FocuZ runs these in order and
waits for each motion step to finish before the next action. Jobs that use GRBL steps need the FocuZ:grbl
controller connected.

!!! note "Open-loop motion"
    Motion "completes" when the controller reports Idle, not when the axis is confirmed to have physically
    arrived — see the [open-loop note](jog-terminal.md#manual-jogging). Homing is what gives position
    confidence.

### Lens activation & homing gate

If the Z axis is enabled but not homed when you Run, FocuZ shows a prompt to **home + jog + run** or
**run anyway**. This protects against marking out of focus on an un-referenced Z. See
[Lenses, Corrections & Calibration](lenses-corrections.md). A [Lens Change](sequencer.md#action-types) action as
action #1 counts like a Home action here — it homes Z itself, so there is no prompt. A **Return to Start** action is
refused at Run when Z isn't homed at that point, or when a Lens Change before it leaves a lens other than the one the
run began with installed.

### Rotary zero not set

If the job marks on a rotary whose position shows with a **~** in the Motion window, its zero has not been set, and
**Run** says so before anything starts. Choose **Cancel**, turn the part to where the job starts and press
**Set Zero** (or **Home** when a saved zero can be put back), then press Run again. **Run anyway** marks from the
zero as it is: where the rotary stood when its controller connected or restarted, or where a home left it. That
is not where the rotary stands now if it has turned since.

The warning comes after the other checks Run makes when it is pressed. With a **Resume Job** action in the job it looks
only at the actions the resume will run, and leaves a rotary the resume has a recorded position for to the resume's
own rotary step.

The warning does not show when a **Home (FocuZ)** action homes that rotary before the job's first rotary mark and the
home can put the zero back. See [Homing the BJJCZ rotary](rotary.md#homing-the-bjjcz-rotary) and
[Rotary A / B](rotary.md#rotary-a-b-on-the-focuzgrbl-controller).

## Progress

While marking, a **progress bar** shows where you are — a breadcrumb of group / layer / sublayer / pass —
plus a percentage and an estimated **time remaining**. The bar is split: its **top half** fills
with the action marking now, its **bottom half** with the **whole job**. The percentage and the time cover the
whole job. FocuZ **learns your machine**: each job that finishes compares how long the marking really took with
the estimate, and later estimates — the bar's and the Sequencer's — are adjusted to match. Flat, 3D and rotary jobs each learn
their own adjustment, and importing settings from another PC keeps this machine's. Time spent waiting
for you (a manual focus prompt, a pause) never counts. The time starts from the same estimate the Sequencer
shows beside Add Action and counts down the **whole job**, correcting itself as each action runs (time spent
paused doesn't count against it; the Sequencer's time is hidden while a job runs). When the job ends the bar stays, showing **Complete · 0:00/17:46** — time remaining / how long it
actually took — or where it was stopped. Click the **×** at its right end to close it.

## 3D slice marking

A **3D Slice** action marks a model layer by layer:

- Slices run **top to bottom** by default; check **Inverse** to mark bottom-up, starting at the floor.
- Sublayers (jog, accessory, etc.) can fire on every slice or every Nth slice (Run-every-N).
- **Fill-Through** controls whether the bottom slice is marked. With Fill Through on (any
  perimeter, or none — see [3D perimeters](sequencer.md#3d-layers-the-perimeter)), the model's
  through-holes stay real empty space: carved at full depth alongside the background when a perimeter
  is set, left unmarked without one.
- **Z+ Offset** adds extra depth, entered in **mm** or **slices** (pick the unit next to the value):
    - **With a perimeter**, the slice stack shifts up so the background around the model carves deeper.
    - **Without a perimeter**, the base (floor) slice is marked that many extra times — paired with a
      **Jog** sublayer, each extra pass steps the axis on, driving the profile deeper into the material.

See [Importing Geometry](importing.md) for setting up a 3D job.

## Run isolation

While a job runs, FocuZ locks the things that could disrupt it — the lens selector and per-axis Enable are
disabled, destructive File actions are blocked, and Trace is unavailable. The engine works from a snapshot
taken when you pressed Run, so edits you make during a run apply to the **next** run, not the current one.

## See also

- [The Sequencer](sequencer.md) — building the job.
- [Motion, Homing & Terminal](jog-terminal.md) — motion + accessory relays.
- [Lenses, Corrections & Calibration](lenses-corrections.md) — focus and alignment.
