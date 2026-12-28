# Rotary Marking

Mark cylindrical parts — tumblers, rings, shafts, pens — by rotating the part between marking
passes. The galvo can only mark a flat window at a time, so FocuZ wraps your artwork around the
part in **splits**: it marks one strip, rotates the part, marks the next strip, and so on until
the whole design is on the surface.

Rotary marking always runs through the [**2D Rotary** action](#the-2d-rotary-action) in the
Sequencer — the action carries the job's part and split values, so nothing has to be switched
on or off app-wide. The rotary hardware itself (motor, mode, axis) is configured once under
**Device ▸ Rotary Settings**.

!!! info "Which controller drives the rotary"
    The rotary runs from your BJJCZ laser controller's expansion axis — no extra hardware. It has been
    tested on the Lite boards (**LMCV4-FIBER-M**, **FBLI-B-LV4**), which have a single expansion axis.
    The less common Standard boards (**LMCV4-FIBER**, without the -M), which have two expansion axes, are untested but should work; FocuZ
    uses only the first axis. A rotary can also run from the FocuZ:grbl motion controller's X or Y driver —
    see [Rotary A / B](#rotary-a-b-on-the-focuzgrbl-controller). A motorized **Z** for focus works through a FocuZ-compatible Z controller
    (FocuZ:grbl, coming soon), not through the standard laser board's own Z axis.

## Rotary Settings

*(Named **BJJCZ Rotary Settings**, and before that **Rotary Setup**, in earlier versions.)* **Device ▸ Rotary Settings**
holds every rotary. The **Controller** dropdown at the top picks which one the page shows: **BJJCZ** (the rotary on
the laser controller), **FocuZ B (X driver)** or **FocuZ A (Y driver)** (a rotary on the FocuZ:grbl motion controller,
listed while that driver is set as a rotary in Laser Setup ▸ Axis — see
[Rotary A / B](#rotary-a-b-on-the-focuzgrbl-controller)).

**Save** writes the page on screen right away and the dialog stays open; **Close** closes it. If you change something
and then pick another tab, another controller or fixture, or close the dialog, FocuZ asks whether to **Save** or
**Discard changes** first; **Cancel** keeps you on the page with the change. **Esc** closes the dialog the same way as **Close**.

The rest of this section is the **BJJCZ** page.

Rotary Settings keeps **one settings profile per fixture** — **Chuck**, **Roller** and **Turntable** —
and each rotary action is tied to one of them: **2D BJJCZ Rotary (Chuck)** runs the Chuck profile, **2D
BJJCZ Rotary (Roller)** the Roller profile. Set each fixture up once; switching fixtures is just picking
the matching action. The **Fixture** selector at the top of the dialog chooses which profile the
page edits — and the fixture selected when you press **Save** becomes **your machine's rotary type**: its
action is the one offered in the action list, and the Motion window's rotary strip and the Rotary Jog action
use it. The fixture in use is marked **(in use)** in the list, and the note beside it says when a Save would make
another one your machine's rotary. (A project that already contains another fixture's action still runs.) Everything
below is per profile.

The settings are on tabs: **Rotary** (Settings, Rotary Behavior and Motor), **Defaults** (Default Values) and
**Homing** (for a chuck with a home sensor — see [Homing the BJJCZ rotary](#homing-the-bjjcz-rotary); on a Roller or
Turntable page the tab says that homing is for a chuck).

### Settings

- **Invert Direction** — flip the rotation direction for both jogging and marking.
- **Return to 0** — rotate back to the zero position when the job finishes (on by default).
  If a run is interrupted — cancelled or stopped for any reason — FocuZ always returns the
  rotary to zero so the part is never left at an arbitrary angle.
- **Rotation axis** — the axis the part **rotates around**. The artwork wraps *around* that axis: with
  X selected, the art's vertical (Y) direction wraps around the part; with Y selected, the
  art's horizontal (X) direction wraps. Match it to how the rotary sits under the laser.
- **Gear Ratio** — the drive ratio between motor and part, as *n* : 1. At 1 : 1 the motor's
  Steps/Rot is the part's steps per rotation; a 2 : 1 reduction means the motor turns twice
  per part rotation.
- **Roller Ø** — on the Roller profile, the drive rollers' diameter. Surface travel follows the
  roller, so both diameters matter: the part diameter for wrapping the artwork, the roller
  diameter for the motion math.

**Import markcfg7** on this dialog imports the motor parameters (steps/rotation, direction, gear
ratio, speeds, accel) into the profile currently shown. The Device Setup Wizard's import seeds
all three profiles at once — check each page's gear ratio afterwards.

### Default Values

- **Diameter (default)** — a *default* part diameter for new 2D Rotary actions. Leave it blank
  if every job is a different part — each action carries its own diameter either way.
- **Split (default)** — entered exactly as in an action: pick **# of Splits** or **Max Split
  Size** from the dropdown and type the value. A new 2D Rotary action starts with the same
  dropdown choice and value. Smaller splits stay closer to the laser's focus and the field's
  sweet spot; larger splits mean fewer seams and faster jobs. Keep the strip shallow enough
  that its edges are still within your focus tolerance.
- **Overlap (default)** — a *default* overlap between neighboring strips, in mm. A little
  overlap can hide seam lines in fills.

The three defaults only pre-fill a new 2D Rotary action's fields; a blank default leaves the
action's field blank until you enter it there.

### Rotary Behavior
- **Outlines at seams** — how an outline or line that crosses a seam is divided between the two
  splits. Fills always share the full Overlap; this chooses the outline's window. **Exact seam**
  (the default) — divided exactly at the seam and marked once, nothing extended or doubled; a
  positioning error shows as a small break. **Stitch** — each split's outline runs a small fixed
  distance past the seam, the **Stitch** value (0.05 mm, about one spot), which covers positioning
  error without a visible doubled line. **Overlap** — outlines share the fill overlap too, so the
  segment inside it is marked by both splits (a doubled line the length of the overlap at every
  seam). Applies to layers and their sublayers. Open lines in the art always mark, as on a flat job — the
  **Outline** switch only turns closed shapes' outlines on or off.
- **Seam-aware splits (seams avoid geometry)** — lets each seam shift a little (up to about a
  quarter of the split size) to land in the widest nearby gap in the artwork, so seams fall
  *between* letters and shapes instead of through them. The **Gap** field beside it sets the
  narrowest empty band that counts as a seam home (default 0.1 mm) — lower it to let seams use
  very fine gaps, such as the grid lines of a checkerboard pattern.
- **Arc compensation (correct curvature per split)** — the laser projects each strip onto a
  flat plane, but the part surface curves away from it, so marks land slightly stretched near
  the strip edges. Arc compensation pre-corrects for the curvature so design distances land as
  true on-surface distances. The effect grows quickly with split size — it's what keeps
  geometry true when you use large splits, and it lets you size splits by focus alone. Fill lines are
  corrected the same way as outlines, and a fill pattern runs continuously from one split into
  the next. **On by default — keep it on.**
- **Backlash compensation (lash taken up before the first split)** — off by default. When on,
  the rotary overshoots the first strip slightly and comes back onto the position from the
  marking direction, so the first strip is approached from the same side as every later advance
  and gear or chuck play can't land in the first seam. Turn it on for any rotary that shows lash,
  however small — it only adds a short move per revolution.
- **Settle between splits** — the rest the laser takes between one mark and the next inside a
  rotary job: between splits, between layers and sublayers, and between revolutions. **None** (the
  default) starts the next mark as soon as the part is in position; **Short** adds a brief rest;
  **Full** rests as long as it does between separate marks. Step up if marks after a split start
  unevenly or the run pauses between splits. The job's very first mark always gets the full rest.
- **Enable sublayers on layers** — off by default. Enabling it shows **+ Sub** on the layers of
  this fixture's rotary actions, so a sublayer can run on each split right after its layer's pass.
  If a pass per revolution is what you want, use a [group sublayer](#group-sublayers) instead —
  group sublayers are always available and are not affected by this setting. Sublayers that are
  already on a layer stay listed and keep running whether the box is ticked or not. When a job
  holds such sublayers while the box is off, **Run** names them first and asks whether to
  **Continue** or **Cancel**.

Splits are always distributed evenly across the artwork, so the last strip is the same size as
the rest — no thin leftover strip at the end.

## Multi-pass rotary jobs: where to put the Repeat

A rotary job can repeat in three places, and each one means something different:

| Repeat on… | What it does |
|---|---|
| a **layer** | Marks that layer again **on the split**, back to back, before the part turns. Each strip is taken to depth in one go — fewer rotary moves, so the job finishes sooner. |
| a **group** | Sends the group's layers **round the part again** — a fresh set of revolutions, with a return to zero between. |
| the **Rotary panel** (the box beside the *Rotary* title) | Runs **everything in the panel again**, a full turn of the part between. |

A **2D Grid** action has the same three places: its **Rotary** panel, the **Group** inside it, and each grid as
a **Layer** — so a layer's Repeat is still "on the split", the Group's is "round again", and the Rotary
panel's repeats the whole action. With its one Group the last two simply multiply.

For passes that let each strip cool — one pass on every split, then round again — put the count on
the **group** or on the **Rotary panel**, not on the layer. Seam artifacts are then spread across the
job rather than concentrated, which generally gives the better mark.

With 5 passes over 4 splits: a layer Repeat of 5 marks split 1 five times, then split 2 five times,
and so on; a Rotary-panel Repeat of 5 runs 5 laps of 4 splits. Backlash is taken up again at the
start of **every** lap, so each lap's first strip is entered from the marking side just like the
job's first strip.

**The pass count keeps running.** A fill that rotates its angle on each pass keeps stepping, and a
sublayer's **Run every** keeps counting, across group and Rotary-panel repeats — lap 4 is pass 4.

**Layers take turns around the part.** When an action has more than one layer on the same part,
each layer finishes its revolution before the next layer starts — the rotary never switches
between layers on the same split. That keeps consecutive splits on the same settings, which is
what lets them follow one another without a rest (see *Settle between splits* above); switching
settings on every split would cost a full rest each time.

!!! note "Per lap, in projects from earlier versions"
    Earlier versions had a **Per lap** checkbox on the layer. A layer saved with it ticked and more
    than one pass keeps the box and marks exactly as it did — one pass per revolution. Untick it and
    the layer's passes run on the split instead; the box then goes away. For new work, use the group
    or Rotary-panel Repeat.

!!! note "Save, Close, and the ranges"
    Rotary Settings keeps your changes only when you press **Save**. **Close** (or Esc, or ✕) asks whether to
    **Save** or **Discard changes** (or **Cancel**, to stay) when the page has a change that was not saved. Each box keeps to its range — a value past it changes to the nearest limit on Enter
    or when you leave the box. An **empty box turns red** and **Save** stays unavailable until it is
    filled (the **Default Values** boxes may stay empty — that means no default). **Ramp Min** may not be
    above **Max Speed**.

    | Box | Range |
    |---|---|
    | Gear Ratio | 0.001 – 1000 : 1 |
    | Roller Ø | 0.1 – 1000 mm |
    | Default Diameter | 0.001 – 1000 mm (or empty) |
    | Default # of Splits / Max Split Size | 1 – 720 per revolution / 0.001 – 10000 mm (or empty) |
    | Default Overlap | 0 mm or more (or empty) |
    | Stitch | 0 – 5 mm |
    | Gap (seam-aware) | 0.01 – 100 mm |
    | Steps/Rot | 1 – 1 000 000 (whole steps) |
    | Ramp Min / Max Speed / Return Spd | 1 – 65535 pulses/sec (Rotary A / B: Max Speed and Return Spd 1 – 25600, no Ramp Min) |
    | Accel | 0 – 65535 ms |
    | Homing ▸ Seek / Slow find | 1 – 65535 pulses/sec, whole numbers (Rotary A / B: 1 – 25600) |
    | Homing ▸ Pull-off | 0.1 – 180° (BJJCZ: less on a rotary with many steps per turn — see [Homing the BJJCZ rotary](#homing-the-bjjcz-rotary)) |
    | Homing ▸ Tolerance | 0 – 100000 motor steps, whole numbers |

### Motor

- **Steps/Rot** — motor steps per motor rotation (combine with Gear Ratio for the part).
- **Ramp Min / Max Speed** — each rotation ramps from Ramp Min up to Max Speed, in
  pulses/sec. Ramp Min is the starting speed, not a limit — a heavy chuck or part may need a
  lower one to start smoothly without losing steps; a light setup can start faster.
- **Accel** — acceleration ramp time, in ms.
- **Return Spd** — speed used when returning to zero.

### Jogging the rotary

Live rotary motion lives on the **BJJCZ Rotary** strip of the **Motion** window (available while the
controller is connected): jog **CCW / CW** by the set angle, **Set Zero** to define the current
position as zero, and **Go to Zero** to rotate back to it at the Return Spd — with a live
position readout. See [Motion, Homing & Terminal](jog-terminal.md).

The laser controller counts the rotary's position within a fixed range. Before a job whose turns would run past it,
FocuZ unwinds the part by whole turns first (it ends at the same angle). If that cannot be done, the job stops there
with a message and nothing more runs.

A rotary move in a job that does not finish stops the job in the same way, on the BJJCZ rotary and on Rotary A / B:
nothing more is marked, and the message names the rotary, the move (for example the split it was turning to) and the
reason. FocuZ then returns the rotary to zero when it can. Check where the part stands before running again. A
**Stop** you press yourself still ends the job as a stop.

When a rotary action is interrupted and the rotary does not get back to zero (the controller is not connected or not
ready, or the return itself does not finish), a message says so with the reason. A jog or **Go to Zero** from the
Motion window that does not finish shows one message with the reason too, and so does a Preview trace.

### Homing the BJJCZ rotary

A chuck can have a **home sensor** wired to the FocuZ:grbl motion controller, on the controller's input for the
BJJCZ rotary. Each rotary has its own home sensor input there; the tip on **Enable rotary home sensor** names the
connector. Tick **Enable rotary
home sensor** on the **Homing** tab of Rotary Settings and set the direction to search, the **Seek** and
**Slow find** speeds, the **Pull-off** and the **Tolerance** (see
[When a home finds the sensor somewhere else](#when-a-home-finds-the-sensor-somewhere-else)). **Seek** can't be above the motor's **Max Speed**, and **Slow find** can't
be above **Seek**. The largest **Pull-off** the box takes follows the rotary's steps per part turn (Steps/Rot × Gear
Ratio): 180° up to about 25,700 steps per turn, less above that (about 71° at 40,000 steps), and none above about
62,500 steps per turn, where this home can't be used. Seek starts at 1000 pulses/sec (or at Max Speed when that is lower): it only decides how long the
search takes, because the slow pass is what finds the position. A **Home** button then shows on the BJJCZ Rotary strip, between **CW** and **Set Zero**, and the
**Home (FocuZ)** action gets a **Home BJJCZ** row.

- Both controllers have to be connected: the laser controller turns the rotary, the motion controller reads the
  sensor. While one is missing, Home is grayed and its tip says why. The motion controller needs firmware build
  **20261225** or later for this home; on an older build the tip says so.
- The home turns the part in short moves until the sensor shows, backs off, passes the sensor once slowly, and rests
  one pull-off before it. It may turn the part **more than one full turn**: a turn of searching plus one short move,
  and more when it starts on the sensor and has to back away first.
- The slow pass's reading is confirmed one step at a time with the part at rest. If the sensor does not show there,
  the home looks for it again in small steps; if it still does not show, the home ends with a message and nothing is
  saved or changed.
- Your **zero** is kept. Home once after pressing **Set Zero**: FocuZ remembers where the sensor sits from that zero,
  and puts the zero back from it the next time you home after the laser controller was reconnected. Later homes
  check the sensor against that saved position (see below).
- With the home sensor enabled, the strip's position shows with a **~** until a zero has been set or put back
  since the laser controller connected. (Without a home sensor the position always shows plain.) A **Home** pressed in the Motion window while there is no zero and no saved sensor position ends with a message
  saying what to do: turn the part to where your job starts, press **Set Zero**, then press **Home** once more.
  A **Home** pressed there that should have put the zero back from the saved sensor position, and could not, ends
  with a message that says why; the **~** stays. Press **Home** again, or turn the part to where your job starts and
  press **Set Zero**.
  While the **~** shows, **Run** warns before a job that marks on this rotary (see
  [Rotary zero not set](marking-tracing.md#rotary-zero-not-set)).
- Pressing **Set Zero** again moves the saved sensor position along with the zero. If you press it while the
  zero was not known yet (after a reconnect, before a home), the saved sensor position is cleared: home once to
  save it again. If the saved sensor position cannot be written to disk at a Set Zero, FocuZ says so: the new one is
  in use until FocuZ closes, and after a restart you set the zero again.
- The zero belongs to the fixture it was set on. Changing the machine's rotary type in Rotary Settings (for example
  from the chuck to a roller) marks the zero as not set, and a **Set Zero** made on another type leaves the chuck's
  saved sensor position alone. Back on the chuck, **Home** puts its zero back from the saved sensor position.
- While its home runs, the **Home** button reads **Stop**. The home then ends when the move in progress has finished.
  In a job, **Pause** holds the home at the same point. A stop pressed while the rotary is unwinding whole turns
  to make room on the laser controller's position counter lets that turn finish first, then ends as a stop.
- Only the rotary being homed moves, and one rotary homes at a time. Each rotary reads its own sensor input, so a
  Rotary A / B resting on its sensor has no effect on this home.

#### When a home finds the sensor somewhere else

Once FocuZ has saved where the sensor sits from your zero, every later home made while the zero is known is a
check: the sensor should be found at the saved position. This is the same for the BJJCZ rotary and Rotary A / B.

- Found within the **Tolerance** on the Homing tab, nothing changes.
- Found farther away, something has moved since the position was saved, and FocuZ asks what:
    - **The rotary moved** (the motor lost steps, or the chuck slipped): the zero is put back from the sensor.
    - **The sensor moved** (the sensor or its target was adjusted): your zero stays, and the sensor's new position
      is saved.
    - **Decide later** leaves both as they are, and the next home asks again.
- The question shows after **Home** in the Motion window and after a home typed in the Terminal. At a rotary row of a
  **Home (FocuZ)** action it holds the job, with the laser off and the rotary at rest, until it is answered;
  **Stop the job** takes the place of Decide later there.
- It does not show on the first home after **Set Zero** (that home saves the position), nor on a home after the
  controller was reconnected or restarted (that home puts the zero back).
- If a rotary row of a **Home (FocuZ)** action was to put the zero back and could not (the log says why), the job is
  held in the same way and asks **Continue** or **Stop the job**. Continue marks from a zero that is not the one
  you set.
- If your answer could not be carried out (for example the controller restarted, or did not confirm the corrected
  position), FocuZ says why and what state the zero is in: unchanged, possibly moved by the difference, or no
  longer set. It then offers **Home again**: only that rotary homes again and its sensor is checked again (a zero
  that is no longer set is put back from the saved sensor position). In a job the job then moves on; **Continue**
  goes on with the zero as it is, and **Stop the job** ends the run. Outside a job the other choice is
  **Leave as it is**.
- If the sensor's new position could not be written to disk, FocuZ says so: the new position is in use until
  FocuZ closes, and the old one is back after that.

**Tolerance** is a whole number of the rotary's own motor steps: one step is one pulse to the driver (a microstep),
as counted in **Steps/Rot**. It starts at **1** for Rotary A / B and **3** for the BJJCZ rotary. **0** asks at any
difference.

- Rotary A / B: the controller notes the very step the sensor trips on, and a sensor that trips near the edge of a
  step can read one step either way.
  When **Steps/Rot** × **Gear Ratio** is not a whole number, a home made in another turn can read one step apart
  with nothing moved, so one step is never asked about for such a rotary, also at **0** (it is written to the log).
- BJJCZ rotary: a slow pass over the sensor finds it to within a few steps, then the home goes back and walks
  those few steps one at a time, so it knows the very step. Each home's log line says how closely the sensor was
  read (*sensor found: within N steps*). If the single steps could not settle it, a difference no larger than that
  N is only written to the log: the home cannot tell a difference that small, so it does not ask.

Under the box, the Homing tab shows the Tolerance in degrees and what the last checked home found, for example
*Last home (2:32 PM): sensor found 2 steps (0.045°) from its saved position*. It covers the homes made since FocuZ
started. When a BJJCZ home read the sensor to more than one step, the line says to how many, and after a
*what moved?* answer it says what was done. On a Roller or Turntable page, which cannot home, these lines are blank.

If a home still asks when nothing has moved, raise the Tolerance to a little above the difference shown there.

**Import Rotary from markcfg7…** pulls rotary parameters from an existing `markcfg7` file, the
same way as the main [device import](hardware-setup.md). The Device Setup Wizard window
([first-run setup](getting-started/first-run.md)) offers the same import in its Rotary Settings
section — including reusing the device's own `markcfg7` — so a rotary can be configured during
first run.

## The 2D Rotary action

The **2D BJJCZ Rotary (Chuck)** and **2D BJJCZ Rotary (Roller)** actions (Sequencer › Marking › **BJJCZ Rotary**; named **2D Rotary (Chuck)** / **(Roller)** in earlier versions) are
a 2D Import that marks through the rotary engine — the only way a job runs on the rotary. Pick
the one for the fixture on the bench: each runs its own Rotary Settings profile (the chuck action
uses chuck math, the roller action roller math), and the one for your rotary type (Rotary Settings) is listed. Both carry
the same **Rotary** section above their content:

- **Part Diameter / Max Split Size / Number of Splits / Overlap** — the job's own values, saved
  with the project and set **once for the whole action** in the Rotary section that sits above
  the layers: one part per action, shared by everything the action marks. Values pre-fill from
  the Rotary Settings defaults when the action is created; fields with no default start blank.
  **Diameter, a split, and overlap are required** — the run and trace are blocked, with a message
  naming the missing field, until they're entered (an overlap of 0 counts as entered). Different
  actions (or different projects) can target different parts without touching the device setup.

    **Number of Splits is per revolution.** The part is divided into exactly that many strips —
    24 splits is 15° each on any diameter — with the grid starting at your artwork, so nudging the
    art moves the whole result round the part without re-cutting a single seam, and a full wrap
    closes on a seam. Strips that hold no artwork are simply skipped: a 90° logo on 24 splits marks
    6 of them. Numbers that divide 360 (24, 36, 12…) give whole-degree strips.

    **One box, two ways to fill it.** The dropdown beside the box chooses whether you are entering
    a **Max Split Size** or a **# of Splits**; switching it just shows the other value. Type a Max
    Split Size and FocuZ works out the fewest splits per revolution whose band (strip plus overlap)
    fits inside it; type a # of Splits and the size becomes the width that number gives. Changing
    the diameter or the overlap never changes a number you've chosen — the size follows it.
    Projects made before the count existed carry only a size and keep marking exactly as they did;
    enter a number (or retype the size) to move them onto the per-revolution grid.

    Below the fields, a readout shows what those values actually produce:

    ```
    C 40.527 mm · 1 step 2.53 µm · art wraps 337.6°
    15° per split · 23 of 24 marked · 666–667 steps (±1)
    ```

    **C** is the part's circumference, and **1 step** is how far the surface moves per motor
    step — the finest seam placement the rotary can manage on this part. **art wraps** is how
    far your artwork reaches around the part: `360.0° ✓` means it closes exactly, and anything
    past a full turn is flagged. The second line is the split itself — how many **degrees** of
    the part each split covers, how many of the splits actually mark, and how many motor steps
    the part turns between them (a range marked *seam-aware* means seams have shifted into gaps
    in the artwork). The count and size themselves sit in the split row above, so they are not
    repeated here. A band wider than the lens field, or wider than your Max Split Size, is
    flagged here too — the job is held until the field limit is met.
- **Start Offset** — optional, in part degrees: rotates the whole job's starting orientation
  on the part without changing the rotary's Set Zero position. Handy for marking at a specific
  clock position, or spacing repeat jobs around the same part. 0 (or blank) = none; Return to
  0 still returns to the true zero.
- **Sublayers on the rotary** — where a sublayer is attached decides when it runs. On a **layer**
  it is a **Mark** or **Groove** that runs on every split, right after the layer's pass on that
  split. On the **group** it runs per revolution, after the group's layers — a Mark that goes round
  on its own, or a **Jog** / **Terminal** that fires once between revolutions. See
  [Sublayers in rotary jobs](#sublayers-in-rotary-jobs).

Rotation axis, mode, motor settings, and the split-quality options still come from Rotary Settings — the
action carries only the job values. Because rotary is per-action, nothing is left switched on
afterward — other actions and later jobs are unaffected.

## The 2D Grid action

**2D Grid (Chuck)** (Sequencer › Marking › Rotary) is 2D Rotary with every split divided into a
grid of cells shared between two sets of settings — for checkerboard textures, comparing two
settings side by side around a part, or simply spreading heat by marking a split cell by cell
instead of all at once.

It reads like 2D Rotary:

| Shown as | What it is |
|---|---|
| **Rotary** (the panel on top) | The part: Part Diameter, splits, Overlap, Start Offset — and a **Repeat** that runs the whole action again. |
| **Group** (inside it) | Holds the grids. Its **Repeat** sends them round the part again; **+ Layer** adds another grid. |
| **Layer 1**, **Layer 2**, … | One grid each: its artwork, its cells, and a **Repeat** that marks it again on the split. |
| **Grid 1.1** and **Grid 1.2** | The two halves of Layer 1's checkerboard, each with its own settings. A renamed half reads **1.1 Logo**. |

- **Several grids in one action.** **+ Layer** on the Group's header adds another grid — Layer 2 with
  Grid 2.1 and 2.2 — with its own artwork and its own cells, order, link and padding. They all
  share the part values at the top. On each split every grid marks in turn — Layer 1, then Layer
  2 — before the part turns. To finish one grid all the way round before the next starts, put
  them in separate actions.
- **Content belongs to the grid.** The Content section sits at the top of each layer: import, size,
  location and transform apply to both of its halves. Below it, **Link Layers** (on by default)
  keeps the second half collapsed and gives it every setting of the first. Turn it off to open the
  second half and give its cells their own power, speed, fill and so on; turn it back on and it
  follows the first half again.
- **X # of Cells / Y # of Cells** divide each split. Along the wrap the cells are equal in
  **degrees**, so the grid is even around the part; along the rotation axis they are equal in
  **mm**, with the cell size to 5 decimals and the last row taking the remainder up to the edge of
  that grid's art. Beside each box the cell's size on that axis is shown — mm around the part for
  the wrap axis, mm of distance for the other — to three decimals, with a `~` when the true value
  has more. The readout adds a line with the cell size in degrees, and **Show splits on canvas**
  draws the cells inside the seams.
- **Cell padding** leaves an unmarked gap between cells — for melt pools or any breathing room you
  want. Every cell edge pulls in by half the padding, seams and the outer edges of the art
  included, so the gap is the same everywhere around the part, including where the wrap closes at
  360°. With a padding set, the seam Overlap and Stitch options do not apply to that grid (the
  padding is the gap); the Overlap box grays once every grid in the action has a padding. The
  canvas draws each padded cell as its own rectangle, and the cell-size labels add how much of
  each cell is marked.
- **Cells alternate between the two halves** in both directions — the upper-left cell of the first
  split is Grid 1.1 — and the pattern carries on across the seams, so an odd cell count still
  checkerboards. If the count around a fully wrapped part is odd the pattern cannot meet itself;
  the readout says so.
- **Marking order** is per split and always starts at the split's upper-left cell. **X First**
  marks left to right, then the next row down; **Y First** marks down the column, then the next
  column; **X Checker** and **Y Checker** mark every cell of the first half in that sweep, then
  every cell of the second. Each cell is finished before the next begins, and a grid's whole split
  streams as one pass, so the split timing matches 2D Rotary.
- **Repeats.** The halves have no Repeat of their own. A **Layer's Repeat** marks that grid again
  on each split; the **Group's Repeat** sends the grids round again and the **Rotary** panel's Repeat
  runs the whole action again — the same rule as every rotary action (see *Multi-pass rotary jobs* above). Clearing a half's Mark checkbox drops
  its cells. Variation is not offered on a grid. Sublayers are: **+ Sub** on a layer's header adds
  one to that grid (see [Sublayers on a grid](#sublayers-on-a-grid)), and the **Group** can carry
  [group sublayers](#group-sublayers). Importing a file with several
  layers asks which of them to bring in — all by default — and puts the chosen ones together into
  that grid.
- **Each half's eye shows its own cells.** With both eyes on the canvas shows the whole art as
  imported; hide one half and only the other's cells of the art remain, so you can see the
  checkerboard each will mark. Each half's fill preview is clipped to its own cells the same way.
  In the layer tree the shared art is listed after the two halves, since both mark it.

## Placing more than one piece of art

Position along the wrap direction is **absolute**: where art sits on the canvas is where it
lands on the part, measured around the circumference from the rotary's zero position. Moving a
piece of art along the wrap axis moves it *around the part*; moving it along the other axis
moves it along the part's length. That means two pieces of art always land in the same places
on the part no matter how you organize them — but *how* they mark differs:

| | Same layer | Two layers, one action | Two 2D Rotary actions |
|---|---|---|---|
| **Revolutions** | One | One — all of an action's layers share the same part values, so they share the revolution | Two — each action runs all of its splits before the next begins |
| **Splits & seams** | One split plan across the combined artwork | Same combined plan — seams line up for both pieces | Each action plans around its own artwork — seams fall in different places |
| **Position on the part** | Absolute — identical in all three arrangements | Same | Same |
| **Where filled shapes overlap** | Overlapping areas cancel to unfilled (with the default Even / Odd fill grouping) | Each layer fills independently — the overlap is **marked twice** | Marked twice |
| **Where outlines overlap** | Both mark, on top of each other | Same | Same |
| **Marking settings** | One set shared by everything in the layer | Independent per layer | Independent per layer |
| **Marking order** | All content together, split by split | Layer order *within* each split, then the part rotates | The first action completes entirely, then the second runs |
| **Fit circumference** | Fits the combined width of all the layer's art | Fits each layer's own art | Fits each layer's own art |

!!! tip "Which arrangement to use"
    Use the **same layer** when the pieces share settings and you want one revolution.
    Use **separate layers** for per-piece settings while keeping one revolution and aligned
    seams. Use **separate actions** only when the jobs must be sequenced independently — for
    example with a jog or an operator prompt between them — at the cost of a second revolution
    and seams that don't line up between the two.

Nothing warns about overlap: overlapping art simply marks as the table describes. Artwork that
reaches more than a full circumference **is** flagged in the Rotary readout
(`art wraps 395.9° ⚠ over 360°`) and still marks — everything past a full turn wraps onto
whatever already occupies that angle. The preview shows the true result either way.

## Previewing splits

In the [Preview](marking-tracing.md) of a 2D Rotary action, a vertical **split slider** appears
beside the playback slider. Playback follows the job **in the order it marks**: each layer goes
all the way round the part before the next one starts, every repeat plays as often as it marks,
and a sublayer appears on the passes that run it.

- The split slider has one stop for each time the part sits on a split. A job that goes round
  once has one stop per split; with several layers or repeats the readout also names the trip —
  **Rev 2/5**, **Split 3/24**.
- By default the preview shows **one stop at a time**, centered in the canvas — exactly the
  strip the galvo will see. Move the slider to step through them.
- The horizontal playback slider and the split slider follow each other: scrubbing playback
  advances the stop; picking a stop jumps playback to its beginning. While you scrub, the
  readout beside the slider names what is marking — the layer or sublayer, and its pass.
- A layer that repeats shows **×N** on its row, and all of its passes are in the playback, each
  with its own fill angle when the angle steps between passes.
- The **All** button shows the whole job at its true position instead.
- **Sublayers** have a row of their own in the preview's outline — a layer's sublayers under
  their layer, a [group sublayer](#group-sublayers) after its group's layers. Select a row to
  preview that sublayer alone. On a 2D Grid, a layer's own sublayers are listed after its two
  halves and show cut to their own cells, a Groove's band in red.

Seam-aware splits and arc compensation show up in the preview exactly as they will mark.

Group sublayers and a grid's sublayers are also listed in the layer tree beside the canvas, after
the layers they follow, and their fill preview on the canvas shows what they will mark.

## Sublayers in rotary jobs

On **2D Rotary**, **2D Rotary (Roller)** and **2D Grid**, where a sublayer is attached decides when
it runs:

| Attached to | Added with | Runs | Can be |
|---|---|---|---|
| a **layer** | **+ Sub** on the layer's header | **on the split** — right after the layer's pass on that split, while the strip is still under the lens | Mark, Groove |
| the **group** | **+ Sublayer** on the group's header (pick it with the **▼** beside **+ Layer**) | **per revolution** — after the group's layers have gone round | Mark, Jog, Terminal |

**+ Sub** on a layer is shown once **Enable sublayers on layers** is ticked in
[Rotary Settings](#rotary-behavior) (it is off by default); **+ Sublayer** on the group is always there.

### Layer sublayers

A layer's sublayer fires after the layer's pass that **Run every** names, on every split, and marks
its **Repeat** passes back to back there before the part turns. It adds no revolution of its own.

- **Mark** re-marks the layer's artwork with the sublayer's own settings — a cleanup or colour pass
  that should follow the layer immediately.
- **Groove** (the rotary name for the Cut mode) marks its offset band clipped to each split — it is
  for grooving and deep engraving around the part, sectioned by splits like all rotary content, and
  is not a tube through-cutting mode.
- A move between revolutions — a Z step — is a **group** sublayer: **Jog** and **Terminal** are
  offered there, not on a layer.

!!! note "Jobs saved before this rule"
    A layer sublayer saved with **Per split** off still takes a revolution of its own, exactly as it
    did, and shows a **Per split** box in its header. Tick it to put the sublayer on the split — the
    box then goes away. A layer **Jog** or **Terminal** sublayer from an older job keeps firing once
    per wrap, between revolutions. Nothing in an existing job changes until you change it.

### Sublayers on a grid

On a **2D Grid** action a layer is a grid, so its sublayer is a small grid too. Press **+ Sub** on
the layer's header; the sublayer is listed at the bottom of that layer, under both of its halves.

- It marks on each split right after the grid's pass that **Run every** names — its **Repeat**
  passes back to back — and then the part turns.
- It has its own **Link halves**, **X # of Cells**, **Y # of Cells**, **Cell padding** and
  **Marking order**, so it is marked as a checkerboard like everything else on a grid. Its cells
  do not have to match the grid's.
- With **Link halves** off, a second panel under the sublayer holds the second half's settings.
- **Mark** re-marks the grid's artwork; **Groove** marks a band along it, and each half's settings
  build that half's band.

### Group sublayers

On **2D Rotary** and **2D Rotary (Roller)** a sublayer can also be attached to a **group**: on the
group's header press **▼** beside **+ Layer**, choose **Sublayer**, then press **+ Sublayer**. A group sublayer is listed at the bottom of the group, below
its layers, and runs **after** them — per revolution, never on each split:

- **Mark** takes its own trip round the part with its own settings. It has no artwork of its own;
  its **Source** says what it marks:

    | Source | What it marks |
    |---|---|
    | **Each layer** | every layer of the group in turn, each inside its own border |
    | **Boundary** | one region around all of the group's artwork — overlapping art is marked once, and enclosed areas that are not artwork stay clear |
    | *a layer's name* | that layer's artwork; it follows the layer if you move, resize or rename it |

- **Jog** or **Terminal** fires once, between revolutions — the place for a Z step.
- **Run every** counts runs of the **group**, and keeps counting across the group's Repeat and the
  Rotary panel's Repeat: with Run every 2 it runs after the 2nd, 4th, 6th time the group goes round.
- **Repeat** is how many passes it marks on each split during its revolution.

If the layer a group sublayer points at is deleted, the Source shows it as missing and Run and Trace
stop until you pick another — it is never switched to a different layer for you.

**+ Group** sits on the Rotary panel's header on these actions.

#### On the 2D Grid action

The **Group** header of a [2D Grid](#the-2d-grid-action) action offers **+ Sublayer** as well, from
the **▼** beside **+ Layer**. A
group sublayer sits at the bottom of the Group, under the last grid, and runs after the grids have
gone round — every **Run every** revolutions of the Group. Its **Source** lists the grids by the
names you see on screen (**Layer 1**, **Layer 2**, …) in place of layers.

A **Mark** group sublayer here is a small grid of its own. Under the Source it has its own
**Link halves**, **X # of Cells**, **Y # of Cells**, **Cell padding** and **Marking order**, and it
marks its source as its own checkerboard, split by split:

- With **Link halves** on, both halves of its checkerboard use the sublayer's settings.
- With it off, a second panel appears directly under the sublayer holding the second half's
  settings, starting as a copy of the first.
- Its cells do not have to match the cells of the grids it marks over.

**Jog** and **Terminal** work as above: once, between revolutions.

## Variation in rotary jobs

[Variation](sequencer.md#variation) is worked out on the whole design, not per split: a Layer or
Fill ramp runs once across the entire wrap, a Segment or Chord ramp continues through a seam on
the far side exactly where it left off, and Quadrant tiles are the design's tiles regardless of
where the seams fall. Nothing restarts at a split.

## Chuck vs. Roller

Each is a **fixture profile** in Rotary Settings with its own action:

- **Chuck** — the part is gripped and rotated directly. One motor rotation (through the gear
  ratio) is one part rotation, regardless of part size. Backlash compensation lives here.
- **Roller** — the part rests on powered rollers. The rollers move the *surface*, so surface
  travel depends on the roller diameter, and how far the part turns depends on both diameters.
  Enter the part diameter and the roller diameter and FocuZ handles the conversion.
- **Turntable** — a profile for a part that spins about the beam axis; its motor settings drive
  the **Rotary Jog** action today, and its marking action is on the roadmap.

## Rotary A / B on the FocuZ:grbl controller

A rotary can also run from the **FocuZ:grbl motion controller**, on its **X** or **Y** motor driver, in place of the
laser controller's expansion axis. The letters are fixed: a rotary on the **Y driver is Rotary A**, one on the **X
driver is Rotary B**. A driver set as a rotary works in **degrees**; X / Y jogging, homing and saved positions leave it
out.

!!! info "What it needs"
    The motion controller needs firmware build **20261225** or later; on an older build FocuZ says so and offers no
    rotary features on it. Projects that use Rotary A / B open only in a FocuZ version that has the feature.

### Setting it up

1. Plug the rotary's motor into the motion controller's X or Y driver. If a linear stage was on that driver, park it
   **off its limit switches** before unplugging it.
2. Open **Device ▸ Laser Setup ▸ Axis** and tick **Rotary on X** or **Rotary on Y**.
3. The first time, FocuZ asks for the rotary's **Type** (Chuck or Roller) and how to start: **Import from BJJCZ**
   copies your BJJCZ rotary settings of that type (the homing settings and the Motion window's jog amount are this
   rotary's own and are not imported),
   **Manual** starts from defaults. **Cancel** leaves the box unticked.
4. **Rotary Settings** opens on that rotary (the button beside the tick opens it too, and so does
   **Device ▸ Rotary Settings** with its **Controller** dropdown). Press **Save** there, then **Close**.
5. Press **Save** in Laser Setup: that saves the tick, and the rotary's settings then go to the controller. From then
   on, a **Save** in Rotary Settings writes that rotary's settings to the controller right away.

Un-ticking a driver sets it back to a linear axis on the controller as well. Until the controller has taken that,
FocuZ sends no X / Y move to that driver: the move is held with a message, and the Terminal's mode line shows the
driver as *still set as a rotary on the controller* until its settings have been written.

The FocuZ B / FocuZ A page is the BJJCZ one with these differences:

- **Type** in place of the fixture pages — one rotary, one type. A job made for a chuck does not run on a roller.
- **Axle direction: along X / along Y** — the direction the rotary's axle lies in the laser's field. It is not the
  driver the motor is on.
- **Max Speed** and **Return Spd** stop at **25600** pulses per second, and **Ramp Min** is not shown (the motion
  controller always ramps from rest). An imported speed above 21333 comes in as 21333.
- **Return to 0 — by the shortest way**: off, a return unwinds every turn the part made; on, the rotary goes to the
  nearest whole turn. Leave it off when a cable or hose turns with the part.
- A **Homing** tab (chuck only): **Enable rotary home sensor**, the direction to search (**Search toward**), **Seek**
  and **Slow find** speeds, the **Pull-off** in degrees and the **Tolerance** (see
  [When a home finds the sensor somewhere else](#when-a-home-finds-the-sensor-somewhere-else)). The pull-off has to
  take at least 0.1 s at the seek speed. **Search toward** is a setting of its own: it does not follow **Invert
  Direction**, and an import does not change it.
- **Save** checks that the motion controller can hold the values. A combination it cannot — for example **Max Speed**
  25600 with an **Accel** of 0 or 1 ms at 3200 steps per turn — is refused, and the message names the box to change.

!!! warning "Check Steps/Rot after an import"
    After **Import from BJJCZ** the **Steps/Rot** box is highlighted. It is right only when the motor is on a driver
    with the **same microstep setting** as before; when the motor moved to a different driver, enter that driver's
    value. Steps/Rot also sets the real speed. **Check it:** jog 360° in the Motion window — the part must make exactly
    one turn.

!!! note "FocuZ holds the rotary's controller values"
    FocuZ writes the rotary's values to the motion controller on Save, when it connects and when a job or trace starts
    (once at the start, before anything runs, and again as each Rotary A / B action begins). A trace checks only the
    rotaries of the actions it traces; the rotary rows of a **Home (FocuZ)** action are checked when the job runs.
    A rotary value changed in the Terminal is replaced the next time. One controller used from two PCs follows
    whichever connected last.

A very long move is made in legs. When a move's target is more than 1,000,000 motor steps from where the motion
controller counts from — **Go to Zero** after many turns one way, or one jog of many turns on a rotary with a high
step count — the rotary stops briefly between legs and then goes on to the same target. At 16,000 steps per turn a
leg is about 63 turns; at 320,000 it is 3 turns. The laser is off during every rotary move, so a mark is not affected.

### Actions

With a driver ticked, the action list gains a **FocuZ Rotary** group: **2D Rotary A / B** and **2D Grid A / B** (2D
Grid is a chuck action), and **Rotary Jog A / B** under Motion. They work like the BJJCZ actions described on this
page; the BJJCZ ones are now listed as **2D BJJCZ Rotary (Chuck)** and **2D BJJCZ Rotary (Roller)** under **BJJCZ
Rotary**. Existing projects open unchanged.

### Homing and zero

The rotary's **zero** is where you press **Set Zero** in the Motion window. With a home sensor fitted, **Home A** /
**Home B** (Motion window, and rows in the **Home (FocuZ)** action) finds the sensor and keeps your zero: FocuZ
remembers where the sensor sits from the zero you set, and puts the zero back from it after the controller restarts.
Until a zero has been set or restored, the position shows with a **~**, and **Run** warns before a job that marks on
that rotary (see [Rotary zero not set](marking-tracing.md#rotary-zero-not-set)).

- Each rotary has its own home sensor input on the controller: Rotary A's sensor and Rotary B's go to different
  connectors. The tip on **Enable rotary home sensor** (Rotary Settings ▸ Homing) names the one for the rotary on
  screen.
- Fit the sensor's target on the **part side** of any gearing. A home may turn the part up to **one and a half
  turns**.
- FocuZ saves where the sensor sits on the first home after you press **Set Zero**; later homes check the sensor
  against that saved position. Within the **Tolerance** on the rotary's Homing tab your zero and the saved position
  stay as they are; beyond it FocuZ asks what moved, the rotary or the sensor (see
  [When a home finds the sensor somewhere else](#when-a-home-finds-the-sensor-somewhere-else)). Pressing **Set Zero** again moves the saved position along with the zero; pressed
  while the position still shows a **~**, it clears the saved position (home once to save it again).
- **Home A** / **Home B** is done when the controller itself shows the rotary as homed. If the home was stopped, or
  the controller does not show it as homed, FocuZ says so and nothing about the zero changes. A home that is stopped
  before it has started is not sent afterwards.
- A **Home** pressed in the Motion window that should have put the zero back from the saved sensor position, and
  could not, ends with a message that says why; the **~** stays. Press **Home** again, or turn the part to where
  your job starts and press **Set Zero**. (In a job, a Home row asks whether to continue or stop instead.)
- Without a sensor there is no Home: set the zero by hand after each controller restart.
- In a resumed job, FocuZ asks about a rotary's position before the first action that turns it — a rotary action, a
  Rotary Jog or a Home row. A Home row that puts the zero back from the saved sensor position asks nothing.
- In the Home action the rotary rows are **Home BJJCZ**, **Home B**, **Home A**, and they home in that order. The **Home X** / **Home Y** row of a driver set as a rotary is not shown.

## Rotary Jog

**Rotary Jog (BJJCZ)** (Sequencer › Motion) turns the part as a step inside a sequence — between
marks, or to present the next face. The action shows your machine's **rotary type** (set in Rotary
Settings — its profile's motor settings apply); choose **Rotation (degrees)** or **Distance (mm)** of part
surface, the direction, and the amount. A distance needs the part's diameter — enter it on the
action, or leave it blank to use the profile's Part Ø default. The live jog strip on the Motion window
shows the same rotary type.

Jogs add up to the exact angle. A rotary stands on whole motor steps, so one jog can end a fraction of a step from
the angle asked for; the next jog starts from the angle the one before it aimed at, not from the rounded place. A job
that indexes a part with 36 jogs of 10° ends after exactly one turn. This holds while the rotary still stands where
the last jog left it and its zero is the same one: after **Set Zero**, a home that puts the zero back, or anything that
leaves the rotary at another angle (a marking action, **Go to Zero**), the next jog starts from where the rotary
stands. It is the same for the BJJCZ rotary and Rotary A / B, in a job and on the Motion window's strips.

A jog starts from the position the rotary reports. If the laser controller does not report it, the jog is not made:
a **Rotary Jog (BJJCZ)** action stops the job and says why, the Motion window's strip shows a message, and the strip's
position reads **--** until the next reading.

## See also

- [Hardware & Device Setup](hardware-setup.md) · [The Sequencer](sequencer.md) ·
  [Marking & Tracing](marking-tracing.md)
