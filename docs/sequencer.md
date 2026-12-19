# The Sequencer

The Sequencer is the heart of FocuZ. A job is an **ordered list of actions** that FocuZ runs top to bottom
when you press Run. If you're used to the object/pen model of other galvo software, read
[How FocuZ works](index.md#how-focuz-works) first — the sequence-of-actions idea is what everything below
builds on.

## Structure: groups, layers, sublayers

Your job is organized as a tree:

- **Groups** hold layers and can **repeat** as a unit.
- **Layers** carry an action and its marking parameters.
- **Sublayers** are extra passes attached to a layer (a second marking pass, a jog, a cut, etc.). A **Jog**
  sublayer moves an axis by a distance each time it fires; moving to a set position is planned as an action of
  its own.

To **add** to the tree, use the add button on the right of a header, beside its **Repeat**. On a group header it
reads **+ Layer**; press **▼** beside it to switch it to **+ Group** (or **+ Sublayer** on rotary actions), then press
it to add one. A layer's header has **+ Sub** for its sublayers.

A **3D action** (3D Slice, 3D Cut, 3D Shadow) holds **one layer** — one model stack, sliced top to bottom with its
own settings — so its group header has no **+ Layer**. For another model with other settings, add another 3D action;
to run several of them again and again, loop them with a **Goto Action**. Several models can still share one 3D layer
(they slice as one solid where they overlap).

To skip a node without deleting it, **right-click** it in the canvas [layer tree](canvas.md#the-layer-tree)
and choose **Disable marking** (**Enable marking** turns it back on). A disabled node is gray in the tree
and in its header, isn't drawn on the canvas, and doesn't mark. The same menu works on an imported file or a
single object inside a layer, and on a multi-selection it acts on everything selected.

To skip a **whole action**, right-click the action's row in the layer tree and choose **Disable action**
(**Enable action** turns it back on). It works on every kind of action — marking actions, and steps such as a
GRBL command, a jog, a Delay, a Pause, a Stop, a Goto or a Lens Change. A disabled action keeps its place and
its number, and is gray in the tree and in its header. **Run**, **Trace**, the **Preview** and the time estimate
treat it as if it were not in the sequence: it does not mark, move or send anything, its boxes are not checked,
and its artwork is not drawn on the canvas. A **Goto** that points at a disabled action continues with the next
action that runs. It is saved with the project, and it can't be changed while a sequence is running.

Groups can be **collapsed** to keep a big
job tidy. To **reorder**, right-click a layer, group, sublayer or action in the layer tree and choose **Move up**, **Move down**,
**Move to top** or **Move to bottom** — the marking order follows. The same menu **copies and pastes** layers, groups,
actions, files, objects and sublayers, also between projects (see [the layer tree](canvas.md#the-layer-tree)).
To **delete** a group, layer or sublayer, right-click it in the layer tree — or right-click its header in the sequencer —
and choose **Delete** (see [Deleting](canvas.md#deleting)); the same menu sets a layer's
[colour](canvas.md#layer-colours).

Deleting a layer, group or sublayer also removes its artwork from the canvas —
the imported art, its border and any cut paths — unless another layer still uses it. One **Ctrl+Z** brings
back the node and its artwork together.

### Repeats & run-every-Nth

- **Passes** repeat a layer's mark N times.
- **Group repeat** runs a whole group multiple times.
- **Run every N** on a sublayer fires it only on every Nth pass or 3D slice (e.g. a jog or accessory step
  every 10th slice rather than every one).
- **Run once after all** on a Mark or Cut sublayer fires it once more after its layer's final pass and that
  pass's sublayers — a finishing or cleaning pass. Set **Run every** to 0 to make it fire *only* at the
  end. Not offered on rotary actions.

## Action types

Adding an action opens a picker grouped by purpose:

**Marking**

- **2D Import** — mark imported 2D art (see [Importing Geometry](importing.md)).
- **2D Cut** — mark an offset **cut band** around imported 2D art (see [The Cut Band](cut-band.md)).
- **3D Slice** — slice a 3D model and mark it layer by layer.
- **3D Cut** — mark an offset cut band around a 3D model's outline (see [The Cut Band](cut-band.md)).
- **3D Shadow** — flatten a 3D model to its floor outline and **fill** it like 2D art (see
  [below](#3d-shadow)).
- **Rotary ›** — one action per rotary fixture, each using its own Rotary Setup profile (see
  [Rotary Marking](rotary.md#the-2d-rotary-action)): **2D Rotary (Chuck)** and **2D Rotary (Roller)**
  mark 2D art wrapped around a cylindrical part, with the job's own part and split settings;
  **2D Grid (Chuck)** marks each split as a checkerboard of cells shared between two layers (see
  [The 2D Grid action](rotary.md#the-2d-grid-action)). A fixture whose profile is disabled in
  Rotary Setup isn't listed.

**Sequencer**

- **Delay** — wait a set time.
- **Pause** — stop and wait for you to continue (a modal prompt).
- **Lens Change** — swap lenses in the middle of a job. **Mode** is **Motorized** (FocuZ moves Z) or **Manual** (you
  move Z by hand — described at the end of this entry). Pick the **Lens** to change to;
  in Motorized mode the list shows only lenses that have a field size and a saved focus Z, with each one's label, field
  size, focus Z and Z offset, and a job won't start until a lens is picked. When the run reaches
  it in Motorized mode: a card says the **Z axis will home now** (OK, or Cancel Sequence) → Z homes → the **Lens change** card asks you
  to install the lens (OK commits the change — the new lens's correction and field size apply from here on; the top
  bar shows it) → a card asks you to **confirm the lens change is complete** → Z moves in one move to the new lens's
  **focus + Z offset** → a **Lens changed** card (the safety warning's twin) asks you to **Continue** the job. Every card also offers
  **Cancel Sequence**, and the Run button still pauses or cancels the job while a card is up. If the run ends while a
  change is in progress, FocuZ tells you which lens it has selected so you can check it against the one installed.
  In Motorized mode Run checks the action up front: Z enabled, the controller connected, the lens's focus below the Z
  switch; the action homes Z itself, so it needs no homing before it (as action #1 it counts like a Home action). In
  either mode the lens picker in the top bar is greyed while a job runs — use this action instead.

    **Manual mode** is for machines whose Z is raised and lowered by hand (the Z axis switched off in
    **Device ▸ Laser Setup**). FocuZ moves nothing; the cards walk you through the change: **raise Z by hand** until
    there is room → the **Lens change** card asks you to install the lens (OK commits the change) → **move Z by hand
    until the new lens is in focus** on the work → the **Lens changed** card asks you to **Continue**. It needs no
    motion controller and no saved focus Z, so every lens with a field size can be picked. A new Lens Change starts in
    Manual mode when the Z axis is off. Run refuses Manual mode while the Z axis is enabled — use Motorized there.
    A Manual change homes nothing, so it does not count as a Home action. The layer tree marks it:
    **Lens Change → L2 (Manual)**.
- **Stop** — end the sequence here. Actions after a Stop are kept in the job but do not run, and **Run** does not
  check them: they can have blank boxes, need an axis that is switched off, or need the motion controller, without
  holding the run back. (An action that a **Goto** jumps to past the Stop does run, and is checked.) **Trace** still
  shows them.
- **Goto** — loop the sequence back to an earlier action. Pick the **target action** and a **Repeat**
  count: on reaching the Goto, the sequence returns to that action `Repeat` times (so the actions in
  between run `Repeat + 1` times total). **Repeat 0** passes straight through, as if the Goto weren't
  there. A run won't start until the Goto has both a target and a repeat count set. A sequence that holds a
  calibration action (Test Grid, WCS Offset, Z Focal Distance, Red Light, Dual Lens Alignment) can't contain a
  Goto — calibration actions never loop. Goto loops can be
  **nested** — a Goto whose loop sits inside another Goto's loop runs its own repeats each time the
  outer loop comes back around.
- **Select Action** — a no-op placeholder (skipped at marking); useful while building.

**Motion** — every action that moves an axis, whichever controller drives it. Items marked
*(FocuZ)* run on the [FocuZ:grbl controller](jog-terminal.md); *(BJJCZ)* items run on the laser
board's rotary port.

- **Home (FocuZ)** — homes the axes you tick, Z first, then X, then Y, at the controller's own homing
  speeds. For Z you can tick **then return to 0**: after homing, Z moves to the selected lens's
  focus, plus the **Offset** you enter (mm; + is up). The note under the rows shows the order for what
  you've ticked, e.g. *Order: Home Z > Home X > Return X > Return Z*. Make it **action #1**: then Run counts
  the ticked axes as homed — no homing prompt, and with Z ticked no lens-activation prompt either — and
  as soon as the homing is done FocuZ repeats Run's checks on the rest of the job, stopping if anything
  is still not right. (Homing lines aren't allowed in a Command action — use this action.) While an axis homes, the Run button
  reads **Cancel All** — see [Jog & Terminal](jog-terminal.md#homing). X and Y
  can return to 0 too, with their own offset: after homing Z, X and Y, the action returns Y, then X,
  then Z. X/Y 0 is the machine's 0 — on an axis that homes toward +, that is right at the limit switch,
  so use an offset that moves away from it (for example −5). A Home action further down the job is
  refused at Run if one of its axes isn't homed yet — move it to action #1. With it as action #1, Return
  to Start goes back to where the Home action left the machine.
- **Axis Jog (FocuZ)** — move an axis as a job step. Pausing the run holds the move and Continue
  finishes it; FocuZ checks the axis arrived before going on.
- **Rotary Jog (BJJCZ)** — turn the rotary as a job step on your machine's rotary type (shown on
  the action; its Rotary Setup profile applies): **Rotation (degrees)** or **Distance (mm)** of part
  surface, the direction and the amount. A distance needs the part diameter — on the action, or
  blank for the profile's default (see [Rotary Jog](rotary.md#rotary-jog)).
- **Return to Start (FocuZ)** — return Z to the machine position it was at when the run started, at the
  feedrate you set (mm/min). X and Y are listed too but can't be ticked yet (they still need testing). The rows
  show each axis's live lens (LPos) and machine (MPos) position, so you can set the action up with no controller
  connected; a warning icon shows beside Duplicate while something would stop the run — hover it for the reason. The
  rows show the **start each axis will return to**, worked out from the sequence as you build it: an
  axis a Home action #1 homes shows where that action leaves it (marked *Action 1*); every other axis
  shows its live position, which becomes the start when you press Run. The lens the Z position is
  measured from is shown under the rows. The run-start position is recorded after the Run
  checks pass (or, with a Home action as action #1, once that action is done). Run refuses the job when Z isn't
  homed at that point (a Home action #1 or a Lens Change before it counts), and when a **Lens Change** earlier in the
  job leaves a different lens installed — the start was recorded with the lens the run began with, so add a Lens Change
  back to that lens first. The return is a move *back by the distance* from where the machine is, and pausing the run
  holds it rather than cutting it short. Run also refuses the job if a homing line in a Command action would home an
  axis that isn't homed yet before a Return to Start brings it back — the start would no longer match. After every
  return FocuZ checks the axis arrived.
- **Return to Saved 0 (FocuZ)** — the same panel, but each ticked axis moves to its saved 0 (Z = the
  selected lens's saved focal position; X/Y saved zeros are not available yet). Requires that axis's limit
  switches to be enabled in both + and − (Device ▸ Connection ▸ Enable Limit Switches); the warning icon says so.
- **Go to Position (FocuZ)** — moves X and Y to one of the [saved positions](jog-terminal.md#xy-positioning-saved-positions)
  you set in the Motion window. Pick the **Position**; picking it ticks **Move X** / **Move Y** for the axes that
  slot holds (untick one to leave that axis where it is). **Raise Z first to MPos** lifts Z out of the way
  before the move — it starts at the top of Z's travel (your controller's homing pull-off) and never moves Z
  down; Z already higher is left alone. **Return Z after** brings Z back to where it was when the action
  started. The moves run at your controller's homing rate. Everything is checked when you press **Run**: the
  slot must hold each ticked axis, and each moving axis must be enabled and homed (a Home action as action #1
  counts) — a warning icon beside Duplicate names anything that would stop it.

!!! note "Return actions only raise Z"
    Both Return actions may only move Z in the + direction. Before a run starts, FocuZ walks the sequence's Z
    moves and blocks the run if a Return action would have to move Z down — or if it can't tell where Z will
    be at that point (for example after a homing command). Fix the sequence so Z is at or below the return
    position when the action runs. X and Y move either way.
- **Command (FocuZ)** — send raw G-code/M-code, **one command per line** — including switching
  **accessory relays** (air assist, vacuum) on/off mid-job. Lines run in order, and the sequence
  doesn't advance until every line — and any motion it started — has fully completed. Arcs
  (`G2`/`G3`) and probing (`G38`) aren't supported on the motion controller — FocuZ flags those
  lines before the run so you can correct them. Give `G1` lines an **F** (feed) — see
  [Feed rate on G1 lines](jog-terminal.md#feed-rate-on-g1-lines). See
  [the relay section](jog-terminal.md#accessory-relays-air-vacuum-more).

**Calibration**

Listed in the order you'd normally work through them:

- **Test Grid** — mark a parameter-sweep grid to dial in settings (see [The Test Grid](test-grid.md)).
- **WCS Offset** — align the mark to the part by dragging a target on the canvas (see
  [Lenses, Corrections & Calibration](lenses-corrections.md)).
- **Z Focal Distance** — find the optimal focal height by marking a stepped-Z test pattern (see
  [Finding focus](lenses-corrections.md#finding-focus-the-z-focal-distance-test)).
- **Red Light** — mark a centered reference square, then align the red guide beam to it (see
  [Lenses, Corrections & Calibration](lenses-corrections.md)).
- **Dual Lens Alignment** — engrave a square with one lens, then mark it through marker ink with a second lens
  while you adjust that lens's offset, scale and angle until the two coincide (see
  [Aligning two lenses](lenses-corrections.md#aligning-two-lenses-dual-lens-alignment)).

## Adding, copying & removing actions

- **Add Action** (top of the Sequencer) appends a new action slot. At the right end of that bar is the sequence's **marking time** (e.g. **≈ 12m 30s**),
  worked out as you build: a thin line under it runs while it's being worked out after a change and goes when the
  time is ready. A **+** after the time means the job also has steps of unknown length (GRBL commands, returns, homing,
  pauses, delays, or a Terminal sublayer that runs). A **?** means part of the job couldn't be worked out. No time shows when the sequence has a
  rotary action, a Z Focal Distance test, a Goto loop or an Axis Jog. A Test Grid is timed from its cells as
  shown on the canvas.
- Each slot starts on the **Select Action** chooser — pick a type from the picker to configure it.
- Once a real type is picked, the slot shows **Delete** and **Duplicate**: Duplicate adds a copy of the action
  (its type, settings and art) after the last action — one **Ctrl+Z** removes it again; Delete removes the action.
  To put a copy somewhere else, or into another project, copy and paste it from the
  [layer tree](canvas.md#copy-paste-and-reorder). An empty chooser slot shows **Delete** only —
  there's nothing to duplicate yet — and the sole remaining slot shows no buttons at all. Every slot, an empty
  one too, is also a row in the layer tree, where right-click moves or deletes it.
- The list always keeps at least one slot. Deleting the **last remaining** action returns it to the
  empty chooser instead of leaving an empty list; deleting any earlier action shifts the rest up and
  renumbers them. All of this is undoable.

## Marking parameters

Per layer:

| Parameter | What it does |
|---|---|
| **Speed** (mm/s) | Galvo speed while marking. |
| **Power** (%) | Laser power (0.001–100). |
| **Frequency** (kHz) | Pulse frequency, clamped to the device min/max. |
| **Q-Pulse** | Pulse-width / energy-per-pulse control. Shown only while **Enable pulse width** is on in [Laser Setup](hardware-setup.md#fiber-pulse-settings) (a MOPA source); the value is kept while it is off. |
| **# of Passes** | Repeats each fill line (or, for a contour fill, each ring) that many times before moving on — like a per-segment pass count. **Unidirectional** and **Thatch** repeat a line in the same direction every time. **Snake** does the same for each straight run of its curve — run 1, run 1 again, round the turn, run 2, run 2 again — and marks each turn once. **Bidirectional** and **Cross** go back and forth along the line. Hidden for Wobble and Hilbert, where it doesn't apply. The whole-layer pass count is **Repeat** in the layer header. |

## Fill types

Pick a **fill** to engrave a filled area (leave it off to mark just the outline):

- **Unidirectional / Bidirectional / Cross** — straight line fills (one direction, back-and-forth, or
  crossed). Set **Spacing** and **Angle**.
- **Snake** — a continuous serpentine fill.
- **Contour** — concentric rings that follow the shape.
- **Thatch** — a tiled weave: each tile has four quadrants of short parallel lines, alternating upright
  and across (set the tile size and phase). It marks one quadrant at a time, every line of a quadrant in
  the same direction.

Common controls: **Spacing** and **Angle** for line fills, **Auto Rotate** (+ **Step**) to turn the fill
angle each pass, and **Center** (where the rings start, as a % of the spacing) for **Contour**.

### Contour style

A **Contour** fill has a **Style**:

- **Rings** — each ring is its own closed loop. The laser turns off and moves to the next ring.
- **Continuous** — the rings of one nest are joined into a single path, so the laser stays on from the
  first ring to the last.

With **Continuous**, two more settings appear:

- **Ramp** — how much of a lap is spent crossing to the next ring. 0 % is a straight step, a larger value
  slides across gradually, and 100 % is a true spiral (the panel then reads **Spiral**). A new layer starts
  at 100 %. The first and last rings are always complete, so both edges of the fill are closed loops.
- **Shift** — moves the crossing that far round on every ring, so the crossings do not line up. Each lap
  gets longer by the same amount, so a shift adds a little fill.

Only rings that sit one inside the next can be joined. A shape with a hole has two nests (one stepping in
from the outer edge, one stepping out from the hole), and a shape with a narrow waist splits into one nest
per side. Each nest is one path, finished before the next starts. **Direction** sets which end a path starts
from.

### Contour direction

**Direction** sets where the rings start and which way they step:

- **Center Out** — rings step in from every edge of the shape and are marked from the middle outward.
- **ID/OD to Center** — the same rings, marked from the edges toward the middle.
- **ID Out** — rings start on the shape's inner edge (its hole) and step outward only.
- **OD In** — rings start on the outer edge and step inward only.

On a ring-shaped area such as a cut-out band, the first two give two nests that meet in the middle, and the
last two give a single nest across the whole band. With **ID Out** and **OD In**, rings that reach the far
edge are trimmed to fit, so turn **Outline** on if that edge needs a full lap. A shape with no hole has no
inner edge: there **ID Out** behaves as **Center Out** and **OD In** as **ID/OD to Center**.

### Where a line fill starts

The **Angle** also decides where a line fill begins and which way it travels. Each line runs in the angle's
direction (0° = left to right), and the lines step across the shape a quarter turn anticlockwise from it — so
the fill starts on the opposite side, at the edge a quarter turn clockwise from the angle:

| Angle | Each line runs | Lines step toward | Marking starts at |
|---|---|---|---|
| 0° | left → right | up | the bottom edge, left end |
| 45° | toward the upper right | the upper left | the lower-right corner |
| 90° | bottom → top | the left | the right edge, bottom end |
| 135° | toward the upper left | the lower left | the upper-right corner |
| 180° | right → left | down | the top edge, right end |
| 270° | top → bottom | the right | the left edge, top end |

Add 180° to start from the other side: the lines lie the same way, but the fill begins on the opposite edge
and each line runs the other way.

- **Unidirectional** — every line runs as in the table.
- **Bidirectional** — the first line runs as in the table, then each line comes back the other way.
- **Cross** — the second set of lines follows the same rule at the angle + 90°.
- **Auto Rotate** — each pass uses its own angle, so each pass starts from its own side.
- With several shapes on a layer, the angle sets where the lines start inside each shape; which shape goes first
  is the order setting below.

The sides are as you see them on the canvas; the mark on the plate starts on the same side.

The small unlabelled box to the right of the fill type chooses the **order** the layer's shapes are marked in.
The fill itself is always worked out once for the whole layer, with the **Group** setting deciding what counts
as filled where shapes overlap, so nothing is marked twice in either setting. A shape is one filled area as the
Group setting produces it, together with its holes: a letter with its counters is one shape, two overlapping
shapes merged by **Union** are one, and the same two under **Even / Odd** are two crescents:

- **Ind** (the default) — each shape on its own, in the order the artwork lists them: its lines, then the outlines
  that bound it, before the next shape. A **Layer**-scope variation runs the whole way on every shape.
- **All** — the whole fill first, then every outline. A **Layer**-scope variation runs once across the whole
  fill, by position, so the gap between two shapes takes its share of the ramp.

Open paths are never filled and mark one by one after the shapes in either setting, and a layer with a single
shape marks the same under both. Cut layers, cut bands and rotary actions do not show the box: a cut band is
marked as built, and a rotary strip always marks its fill and then its outline.

On 2D Import layers, two extra rows shape the filled area itself:

- **Fill Offset** — grow (+) or shrink (−) the fill past the shape's boundary.
- **Hole Inset** — keep the fill a set distance short of the shape's interior holes.

Both shape the area *after* the layer's fill grouping has decided what counts as filled, so overlapping
shapes keep the behaviour you picked — a **Winding #** or **Union** overlap stays filled once you grow it,
and an **Intersection** grows the shared area rather than losing it.

## 3D layers: the Perimeter

3D actions (3D Slice, 3D Cut, 3D Shadow) can carry a **perimeter** — a closed boundary that bounds the
fill around the model's footprint (for a 3D Slice, the area between the perimeter and the model is what
gets carved). Pick a source from the **Perimeter ▾** menu on the layer:

- **Import…** — load a closed 2D path from a file (SVG, DXF, AI, EPS, PDF). It lands the right way up, centered on
  the model's footprint, whatever its position in the file; move or resize it (width / length) from there. Every
  shape in the file becomes its own perimeter.
- **Hull** — the model's outline where it meets the floor (Z 0), plus everything Fill Through carves above it,
  generated for you, so an overhanging model still gets a perimeter around its whole footprint; move the model up or down
  in Z and the Hull follows its cross-section there. Re-importing the model refreshes it. On a layer with several
  models it wraps the ones that mark: disable marking on a model or file and the Hull rebuilds without it, keeping
  its Offset. The Hull is the **outer outline** only: holes in the model, and anything standing inside them, are
  left out of it. Models set apart each get their own outline; models that overlap share one.
- **Circle** / **Square** — a simple shape centered on the model's footprint (set its width/length).

**Several perimeters on one layer.** Circle, Square and Import perimeters **stack**: each one you add joins the ones
already on the layer. A **Hull** always stands alone — picking Hull removes the layer's other perimeters, and adding a
Circle, Square or Import removes a Hull. Stacked perimeters combine into the area that gets marked:

- shapes that **overlap or touch** become one area;
- a shape **fully inside** a larger shape is left **unmarked** (a hole in it);
- shapes **set apart** are separate areas, whatever their size.

Each perimeter has its own row in the layer tree, so it can be moved, resized, hidden or deleted on its own.
**Ctrl+click** or **Shift+click** picks several perimeters of the same layer — in the tree or, with Ctrl, on the canvas — to
move or resize them together.

A perimeter is a normal canvas object — select it to move it or edit it. Moving a selected **Hull** perimeter (arrow keys
or a typed Location) carries the layer's models with it, so the two stay in step; a Circle, Square or Import perimeter
moves on its own. With the **Hull**
selected, the size fields become a single **Off:** (offset) box that grows or shrinks the boundary evenly
all the way around; setting it back to 0 restores the original outline exactly. Above it, in the same place
as a Circle or Square's size boxes, the Hull's current width (**W**) and height (**H**) are shown as plain
readouts — they update as you change the offset, but can't be typed into. Circle, Square and Import perimeters
are sized with their width / length boxes.

**Through-holes stay open** — a model's **through-holes** are treated as real empty space with **any**
perimeter, or none. (A **Hull** perimeter is the model's outer outline — the holes are not part of it.)
What a hole becomes depends on the setup: **with a perimeter**, the hole is carved at full depth along
with the background; **without one**, it is simply left unmarked and stands at the surface.
A **through-hole** here means an opening you can see straight down through, from the top of the model to
its base — the inside of a closed loop, for example. A pocket, a groove or a tunnel that bends is part of
the model's surface and is marked as such. There is no setting for this: to keep a hole solid, close it
in the model. Clean, watertight meshes give the truest holes.

## 3D Shadow

**3D Shadow** turns a 3D model into a flat engraving: the model is flattened to its floor outline (only
geometry at or above the floor counts) and the interior is **filled** like a 2D import — with the usual
fill types, an **Offset** to grow/shrink the outline first, and an optional perimeter to clip the fill.
The **Group** setting controls how the outline's through-holes fill: **Even / Odd** leaves holes open,
**Union** fills them solid.

## Variation

**Variation** changes a parameter as the mark progresses — from the layer's own value (the *first*
value) to a *second* value you enter. Tick **Speed**, **Power**, **Freq** and/or **Q-Pulse** (offered only while **Enable pulse width** is on in Laser Setup; a Q-Pulse ramp saved on a layer is set aside while it is off) and give
each its second value. The section heading reads **Variation (active)** while any parameter is varied,
and a layer that varies a parameter opens with the section already expanded when its project loads.
The second-value boxes work like the main parameter boxes: a box turns red while what you typed has not
been entered yet, and **Enter** or clicking away enters it.

**Scope** — what one ramp runs across:

| Scope | The ramp runs… |
|---|---|
| **Segment** | along each stroke: one fill line, one contour ring, the whole curve of a Hilbert or Snake fill, one outline |
| **Chord** *(Hilbert, Snake)* | along each straight run of the curve |
| **Quadrant** *(Thatch)* | across the lines of each thatch quadrant. Outlines and lines in the artwork mark at the first value |
| **Fill** | across each shape's fill, 0 → 100 % over that fill's own lines, starting again for the next shape — line by line (or ring by ring); on a **Hilbert** or **Snake** fill, along the full length of the curve. Anything that is not fill (an outline, an open line) marks at the first value; a layer with no fill at all behaves as Layer |
| **Layer** | across everything the layer marks in one pass — stroke by stroke, fill first and the outline after it; on a **Hilbert** or **Snake** fill, along the full length of everything marked |

A ticked value whose second value is the same as the first doesn't vary: if every ticked value matches, the
layer marks as a plain fill. In the Settings Library, ticking a Vary box starts its second value at the
layer's own first value, as in the sequencer.

**Dither** (on the Speed, Power and Freq rows, right of each unit; available while that value is varied) is
for ramps that run line by line — Fill, Layer and Quadrant scope on a line fill. A laser sets its power in
steps, and the controller holds speed and frequency in whole steps too (a speed step is a few mm/s, which is
a 2 % change at 100 mm/s; a frequency step is small at 20 kHz but a few % at 500 kHz and above), so such a
ramp can show as bands across the fill — on a speed ramp, narrow bands inside the power bands. With a row's
tick on, neighbouring lines mix the two nearest steps of that value so the average follows the ramp and the
bands go. Each tick is off unless you tick it, and it leaves a steady value, Segment and Chord ramps and
Random untouched. The Settings Library carries them as **Speed Dither**, **Power Dither** and **Freq
Dither**. Q-Pulse has no dither: the source rounds it to its own list of pulse widths.

With Power Dither off, a power ramp changes power only when it reaches the laser's next power step, so each
band of the ramp marks at one steady power. On textures that react to every small change, such as a frost,
leaving Power Dither off gives the cleanest bands.

On a Hilbert or Snake fill, Fill and Layer run 0 → 100 % over the whole fill even when the curve is in
several sections; Segment starts again on each section. Chord needs straight runs of at least 0.25 mm
to show — on a Hilbert fill that means cells that size or larger (a low depth, or a large shape).

**Type** — **1 → 2** ramps from the first value to the second; **1 → 2 → 1** goes to the second and
back — the middle line of a group (both middle lines of an even count), or the middle step of a stroke,
is exactly the second value; **Random** picks a value between the two.

With a **Cross** (crosshatch) fill, each direction ramps on its own under Fill and Layer: the lines along the
fill angle run 0 → 100 %, then the lines across it do — so a 1 → 2 → 1 peak lands on the middle line of each
direction.

A layer always marks its **fill first and its outline after it**, with or without Variation, on flat and
rotary jobs alike. Speed, Frequency and Q-Pulse — and their second values — are always held to your laser's
range when the job marks, even if a value was saved before the range changed.

**Width** is how much of the ramp the change takes (the rest holds the second value). **Slope** bends
the ramp: above 50 % it stays near the first value longer, below 50 % it reaches for the second sooner.

### How the ramp steps along a stroke

The stroke (for Fill and Layer on a Hilbert or Snake fill: the whole fill) is divided into equal steps:
as many **0.25 mm** steps as fit, up to **200** (0.5 % of its length each). Every stroke of 0.25 mm or more
gets at least **two** steps (three with 1 → 2 → 1), so on a stroke shorter than 0.5 mm the steps are shorter
than 0.25 mm. A 10 mm line gets 40 steps, a 100 mm line 200 (0.5 mm each), a 1 mm line four, and a default
thatch's 0.5 mm lines (1 mm tiles) two steps of 0.25 mm each with Segment. The first step marks at exactly the first value and
the last at exactly the second (with 1 → 2 → 1, the middle step is the second value), so every stroke
completes the ramp whatever its length. A stroke shorter than 0.25 mm is too short to ramp and marks at
the first value.

The values in between come from the numbers as you typed them: halfway along is halfway between the
two values in mm/s, %, kHz or ns, and power still goes through your
[Power Map](hardware-setup.md#power-map-device-power-map).

### Variation with # of Passes

**Every pass carries the whole ramp** — with 4 passes each one runs 0 → 100 %, never a quarter each.

- Under the Quadrant, Fill and Layer scopes, every pass of a line carries that line's value.
- A **Unidirectional** or **Thatch** line, and each lap of a **contour ring** or an outline, repeats
  the same ramp on every pass.
- Every pass of a **Snake** run marks with the same values at the same place.
- On **Bidirectional** and **Cross** fills the passes of a line go out and back, and each ramps
  0 → 100 % along its own travel — so the return pass runs the ramp the other way along the line,
  just as neighbouring lines of a bidirectional fill do. For a gradient that builds the same way on
  every pass, use a fill that repeats in one direction.

The time estimate allows for a varied speed. Use variation for gradients, test ramps, or texture
effects: in a [Test Grid](test-grid.md) the second value gets its own axis, and on a rotary job the ramp
is worked out on the whole design ([Variation in rotary jobs](rotary.md#variation-in-rotary-jobs)).
Variation is not offered on 2D Grid layers.

### Ranges and empty boxes

Every number box has a range — hover over the box to see it. A value outside the range is set to the nearest
end when you press **Enter** or leave the box (with a range of 1–1000, typing 0.5 gives 1 and 2000 gives
1000).

An **empty box never runs**: it turns red and stays empty until you type a value — 0 included, where 0 is a
real setting (an offset, a delay). **Run** and **Trace** list every empty box (action, group, layer and field).
Empty boxes are saved with the project, and clearing a box can be undone (**Undo** brings the number back,
**Redo** empties it again). Pressing **Esc** in a box puts its last value back — what you typed is dropped, and an
empty box gets its number again. Disabled groups, layers and sublayers are not checked. A blank **GRBL Command** is fine: it
sends nothing and the run carries on.

While a job runs, an action's own settings can't be changed — its boxes (Delay, Goto, feedrates…), dropdowns (the
action type, a Goto's target, a jog's direction and distance), ticks and lens pick are locked — and the list of
actions is locked too: no add, delete, duplicate, move, paste or Disable action. **Undo** and **Redo** still work
for layer and artwork edits; a step that changes an action waits until the job ends. A Calibration - Offset's
**Apply Offset** also waits. Layer settings stay editable.

A run marks the job **as it was when you pressed Run**. You can keep editing layer settings and artwork while it
runs — also during a Pause — but those edits apply to the **next** run, not the one in progress. That holds for
every marking action, the Test Grid and the Z Focal Distance test included, and for every pass of a **Goto** loop.
Before the first action starts, FocuZ prepares the whole job (the progress bar reads *Preparing the job…*); with
large 3D models this can take a moment.

## Timings

Per-layer or per-action overrides for laser/jump timing (laser on/off, polygon corner, end delays; jump
speed and ramp). Choose **Device** to use this machine's defaults from
[Laser Setup](hardware-setup.md#timing-defaults), or **Custom** to give that layer its own eight values.
A Custom layer keeps every value you set, including any that happen to equal the defaults, so a later change
to the Timing Defaults never reaches it; the small reset arrows put a value back to the current default. A sublayer
has a third choice, **Layer**: it marks with its layer's timings, whatever that layer's mode. A
value you type is saved when you press **Enter** or leave the box.

## Sublayers

A sublayer attaches an extra step to a layer. On rotary actions a sublayer can also be attached to
the **group**, and where it is attached decides when it runs — see
[Sublayers in rotary jobs](rotary.md#sublayers-in-rotary-jobs). Set its **mode**:

- **Mark (Sub)** — a second marking pass with its own parameters (+ Run-every-N and Run once after all).
- **Jog** — move an axis (via the FocuZ:grbl controller) between passes/slices. Right of the Distance box the
  panel shows the **total travel** the run will produce (distance × how many times it fires, from the
  layer's passes or the 3D slice count, Run every, and the group repeat), so a Z step of −0.025 every 6
  passes over 580 passes reads as −2.4 mm total.
- **Terminal** — send raw GRBL command lines (e.g. switch a relay) as a step.
- **Cut** — mark an **offset band** around the path:
    - **Source** — an imported file, the layer **Perimeter**, or a **Border**. An imported file lands the right way
      up, centered on the layer's art, whatever its position in the file.
    - **Offset** (how far out from the path) and **Distance** (band width).
    - Optional **outline**, or a wobble fill for the band.

## See also

- [Marking & Tracing](marking-tracing.md) — preview and run the job you built.
- [Importing Geometry](importing.md) · [The Canvas](canvas.md) · [Motion, Homing & Terminal](jog-terminal.md)
