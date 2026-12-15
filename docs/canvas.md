# The Canvas (Design & Preview)

The canvas is where you place, orient, and preview your work. The toolbar **Preview toggle** switches
between the **Sequencer** layout and the **Preview**.

## 2D vs. 3D view

- **2D** — the flat design view for 2D art.
- **3D** — a perspective view for 3D imports and 3D-slice previews. Switching to a 3D Slice action puts the
  canvas in 3D mode.

### Workspace Offset

In the 3D view, **Workspace Offset** at the right end of the canvas toolbar sets how far the workspace
grid sits below the marked surface. The marked surface always stays at Z0; only the grid moves. It is a
view setting — it never changes what marks, and slicing and every other calculation still work from
Z0 — and it is saved with the project.

| Option | The workspace sits… | Offered |
|---|---|---|
| **Diameter** | one part diameter below the surface — the part rests on the workspace | With a rotary action in the sequence |
| **Radius** | on the rotary axis | With a rotary action in the sequence |
| **Lens Offset** | below the surface by the current lens's offset (on a rotary job, plus the part's radius) | Always |
| **Custom** | below the surface by the distance you enter, 0 to 1000.00 mm | Always |

Diameter and Radius use the **largest part diameter** in the sequence. With **Custom**, a box appears
beside the dropdown for the distance; it starts at 0, which leaves the workspace at the surface. The
2D view and the Preview always show the workspace at the surface, so the control is not shown there.

Whenever the workspace is offset, a **height scale** stands at its back-left corner, from the
workspace up to the marked surface: a tick every 5 mm, a longer one every 10, and a white mark at the
surface. On a rotary job it also marks the axis height and each part surface.

## Navigating

| Action | How |
|---|---|
| **Zoom** | Mouse wheel |
| **Pan** | Right-click drag |
| **Orbit** (3D) | Middle-click drag |
| **Snap to a view** (3D) | Click a face/edge of the **view cube** |
| **Perspective ⇄ orthographic** (3D) | Projection toggle button (top row) |
| **Reset view** | Reset button |
| **Zoom to fit** | Fit-to-content button |

## Selecting & editing

- **Click** an object to select it (a new pick replaces any earlier selection, in every layer);
  **Ctrl+click** on the canvas adds to / removes from the same selection as the layer tree.
- **Right-click ▸ Delete** on an item of a multi-selection deletes every selected object, file and border
  (after a confirmation with the count); one Undo brings them all back.
- **Right-clicking** a group, layer or sublayer (Enable / Disable marking) outlines that row while the menu
  is open and leaves the selection as it is. On an item of a multi-selection, **Disable marking** (or
  **Enable marking**) acts on every selected layer, file and object at once; one Undo puts them all back.
- Selecting a **layer** (tree row, sequencer header or a field) selects its **artwork only**. A **border** is
  selected on its own, from its own row: Ctrl+click skips borders, and a Shift range selects everything
  between its ends except borders.
- Selecting in the **layer tree** highlights the object on the canvas, and vice-versa.
- **Nudge** the selection with the arrow keys (step sizes are set in [Preferences](projects-files.md)).
  **Alt+Up** / **Alt+Down** nudge it in **Z**, with the same steps (Shift and Ctrl work the same way they do for X and Y),
  so a model's height is placed just like its X and Y. Calibration actions (WCS Offset, Test Grid) don't move in Z.
- **Ctrl+click** several items in the layer tree (objects, files, borders, layers) to select them together
  (within one layer, or across layers with **Allow multiple layer selection** on in Preferences) —
  the arrow keys then nudge them all by the same step. Ctrl+click toggles exactly what you click: a layer or
  file with everything in it, or a single segment inside a selected file or layer (the rest stays selected).
- **Shift+click** selects a range: file to file selects every file in between, layer to layer every layer,
  object to object every object (across layers); mixed ends select just the objects in between.
- With **Allow multiple layer selection** on ([Preferences](projects-files.md)), when a selection spans
  **several layers** (layers, or objects from different layers), each of those layers
  marks its Content section *(multiple layers selected)* and shows the **combined** Size and Location;
  typing a Location moves the whole selection, typing a Size scales it about its registration point, and
  the **Angle** and **Turn by** boxes turn the whole selection (see [Rotating](#rotating)).
- Use the **Position / Size / Rotation** controls (and link/unlink X/Y scaling) to place objects precisely —
  see [Importing Geometry](importing.md).
- Every object keeps **its own angle** — turn one object, a few, a whole layer or several layers; see
  [Rotating](#rotating).

### Registration point

The **registration point** is the point of the **box around the art on the workspace** that its **Location** numbers
describe: a corner, an edge middle or the centre of that box. It is also the point that stays put when you **resize**,
and the point the selection turns about with **Turn about: Registration point**.

- **One point for everything.** The 2D chooser (9 points) and the 3D registration cube (27 points) set **one**
  shared point for every layer in every action. Every layer's Location always reads for that point.
- **Only you change it.** Selecting a different layer, switching between 2D and 3D, importing, or adding an
  action never changes it. **Opening a project** keeps the point you are working with; the project's layers
  are read for it.
- **Z-up, like the view cube.** X = left / right, Y = **back** (top of the screen in top view) / front,
  Z = **bottom** / middle / top (3D only; 2D art is flat). The chooser's top row is the cube's back row.
- **Changing it never moves art.** Only the Location numbers change to describe the new point.
- **3D imports** always land as if bottom-centre were chosen: centred on X / Y 0, sitting on Z = 0. Their
  Location then reads for your point.

Example: with **top-left** (back-left) chosen, a 20 × 10 mm part at X 0–20, Y 0–10 reads Location X 0, Y 10;
doubling its width keeps that back-left corner where it is.

### Rotating

Every object — a piece of 2D art or a 3D model — keeps its **own** angle. Rotating is something you do to the
**current selection** in the layer panel's **Transform** section:

- The **Selection** line says what is selected and at what angle(s).
- Both rows work like every box in FocuZ: what you type shows **red** until you press **Enter** or click / Tab out of
  the box — then it applies. The line under the options previews the result while you type.
- **Angle (°)** shows the selection's angle — **—** when the selected items are at different angles. Type an angle to
  set it. **As a group** (the default) turns the selection together to that angle — it needs the items to share one
  angle, and says so otherwise. **Each item** turns every item **in place** to that angle ("straighten these all
  to 0°").
- **Turn by (°)** takes an amount. The selection turns **together** (a layout stays a layout): items at 30° and 0°,
  turned by 20, end at 50° and 20°. The box empties once used — if a turn wasn't what you wanted, **Ctrl+Z**. An empty
  box is simply no turn.
- **Turn about**: the selection's **registration point** — the point its Location shows — or the **workspace origin**
  (the selection swings around 0, 0). Both options are remembered and apply to every layer. The box around the art
  changes shape as it turns, so the Location numbers follow it; a turn by 30 and then by −30 does not land back exactly
  where it started — **Ctrl+Z** does. Several selected layers turn about the combined point their panels show. A turn
  that carries art outside the lens field tells you so.
- Angles show as **0.000 – 359.999**: typing 400 gives 40, −30 gives 330. Turn by takes −359.999 – 359.999.
- **2D art** turns about Z (the rows show Z only). To mirror it, right-click it in the layer tree — see
  [Flip and Mirror](#flip-and-mirror).
- **3D models** turn about all three axes. **Turn by** turns about the **workspace** X, Y or Z axis (each box applies
  on its own); the Angle boxes then show the model's resulting X / Y / Z angles. A turn that changes a model's height
  re-counts its **# of Slices** so each slice stays the same thickness.
- With **Allow multiple layer selection** on, the Angle and Turn by boxes act on every selected layer; with it off,
  on the selected layer.
- **Size** shows the box around the selection **on the workspace** — its footprint, as a ruler on the bed would measure
  it — so a turned part's width and height change with the turn, and **Location** is the registration point on that box.
  Width and height can be set on their own while every selected item sits at a right angle (0, 90, 180 or 270°, or a
  model turned only in quarter turns); at any other angle resizing is proportional (the lock turns on and shows a gold
  mark). Several selected layers show their combined box and follow the same rule. For 3D, **Location Z** is the lowest
  point on the bed (with a bottom registration point) — it changes as a part tilts — and **Slices/mm** reads against
  that real height.
- **# of Slices** and **Slices/mm** belong to the layer: they can be edited whatever is selected in it — the layer, a
  model or a perimeter — and always read the layer's own height. With several layers selected, that row is hidden.
- Fill lines keep their direction when the art turns.
- A layer's **cut sublayer art** turns with the layer — also with **Each item** (when the layer is one item, or its
  items share an angle). On a **3D** layer it follows turns about Z and 180° flips; a tilt (e.g. X 90) leaves the flat
  cut art where it is, and the log says so.
- Perimeters never turn: they keep their own Size and Location. A **Hull** perimeter is rebuilt around the art
  after every move, turn or flip (it keeps its Offset).

### Flip and Mirror

Right-click a row in the layer tree — an action, a group, a layer, a file or an object (or a multi-selection):

- **Flip X / Flip Y** (when 3D models are in it) turn everything under that row 180° about the workspace X or Y
  axis — **other side up**. The part keeps its height: a part whose top sat at Z 0 still has its top at Z 0, so
  you can engrave one side, flip, and engrave the other at the same focus. 2D layers in it mirror.
- **Mirror horizontal / Mirror vertical** (2D only) mirror left ↔ right or top ↔ bottom.
- Always about the **workspace origin**, always on the row you clicked and everything under it (the multiple
  layer selection setting doesn't matter), and one **Ctrl+Z** undoes it — even across actions. A part off-centre lands on the
  mirrored side — FocuZ tells you if any of it leaves the lens field.
- Perimeters stay where they are (a Hull is rebuilt); calibration actions and the Test Grid don't flip.

## What you see

- A **grid** for scale reference (toggleable).
- Imported geometry colored by layer.
- **Fill** and **cut** previews drawn over the shapes so you can see the marking pattern before you run. A preview that
  takes a moment to work out — a large model's cut band, a very fine fill, the fill-through shading under a 3D model — builds in the background while you keep
  working: a slim loading bar at the canvas's top right fills as it lands, then disappears.
- **The same colours in the Preview.** The **Preview** (toolbar toggle) draws every layer's and sublayer's lines in
  that fill's own colour — the colour its fill shows on the canvas and its square shows in the layer tree — so you can
  tell the layers apart while scrubbing through a job. A cut band is red in both views.
- **Very fine fills drawn solid.** A fill whose line spacing is below the **Solid fill below spacing** setting
  ([Preferences](projects-files.md#preferences-edit-preferences), default **0.05 mm**) shows as one solid area in the
  layer's colour instead of its lines — at that spacing the lines blend into a solid area anyway, and the canvas stays
  quick. Holes in the art stay empty. Only the screen changes: the job marks every line, and the time estimate
  counts them. Set it to **0** to always see the lines.
    - It covers every fill on the canvas: layer and sublayer fills, **cut bands** (a 2D Cut / 3D Cut band or a Cut
      sublayer shows as a solid red ring, with any holding-tab gaps left open), **2D Grid** fills (cut to their cells),
      and every fill type, **Wobble** and **Hilbert** included.
    - A **Hilbert** fill has no spacing box: its spacing is set by its **Depth** and the size of the art (the art's
      diagonal ÷ 2^Depth). When one Hilbert fill in a layer is fine enough to show solid, all of that layer's Hilbert
      fills show solid, so they never mix.
    - A cut with **Distance 0** is a single line and always shows as one.
    - The **Preview** always shows lines, so you see exactly what marks. The wrapped 3D rotary view also keeps its
      lines.

## The layer tree

The panel on the left edge of the canvas lists every action, numbered as in the sequencer, with its groups,
layers, sublayers and imported objects. An action with nothing to list under it — a Rotary Jog, a GRBL or
Sequencer action — is a single row, and a slot that has no type yet shows as **(empty)**. Right-click any action
row to move, copy or delete it. Two things decide what you see and what marks:

- **Marking on or off** — right-click a group, layer, sublayer, imported file or single object and choose
  **Disable marking** or **Enable marking**. A disabled line is **gray**: it is not drawn on the canvas and it
  does not mark, whatever its eye says. Everything under a disabled group, layer or file is off with it, and
  each line keeps its own switch: an object turned off stays off until its own line is enabled again (the
  menu tells you when something above it is the reason it stays gray).
- **The eye** — click it to show or hide an object, an import, or a whole layer on the canvas. The eye
  is for viewing only: something hidden with marking still on **still marks**. A line like that carries
  a **warning triangle**, so a hidden object never marks by surprise.

| Marking | Eye | On the canvas | Marks |
|---|---|---|---|
| Enabled | Open | Shown | Yes |
| Enabled | Closed | Hidden — warning triangle in the tree | Yes |
| Disabled | Either | Hidden — gray in the tree | No |

The small square beside a layer or sublayer shows or hides its **fill** preview — it is drawn in that fill's
own colour, filled while the preview is shown and hollow while it is hidden. A **Cut** sublayer always has
this square, on 3D layers too: it shows or hides the cut band. Hiding the layer's perimeter with its eye leaves
the band on the canvas, so you can look at the band on its own.

A layer's eye takes its sublayers with it: closing it turns every sublayer's square off, and opening it turns
them all back on. The same happens when the eye closes because the last row under the layer was hidden, and
when it opens again. Clicking a sublayer's own square changes that sublayer only.

### Deleting

Right-click any row and choose **Delete**: an object, an import, a border, a sublayer, a layer, a group or a
whole action. (A sequencer panel's header offers the same **Delete** on its own right-click.) **Ctrl+Z** brings
a deleted group, layer, sublayer or action back. Rows that are fixed parts of an action — a Z Focus Test's
layer, a 2D Grid's two layers — have no Delete, and the last layer of a group or the last group of an action
stays.

### Layer colours

Each layer and sublayer is drawn in its own colour — its fill and outlines on the canvas, its lines in the
Preview, and its square in the layer tree. Out of the box each layer and sublayer takes the next colour, in order,
from a set of **36** (starting orange, cyan, lime, pink, yellow, blue); only a job with more than 36 starts reusing them.

To choose one yourself, right-click a layer (or sublayer) and pick **Layer color…** (**Sublayer color…**):

- Click or drag on the **colour wheel**, and set **Brightness** with the slider below it.
- Or type the **R / G / B** values (0–255), or a **hex** code such as `#FF8800`. Like the sequencer's boxes, a box
  stays **red** until you press **Enter** or click out of it.
- Or click one of the **Recent colors** — the last six colours you picked (until then, the first six automatic ones).
- **Automatic** goes back to the colour the row gets by its place in the list.

The canvas follows along while the dialog is open. **OK** keeps the colour (one **Ctrl+Z** undoes it);
**Cancel** puts it back as it was. The colour is saved with the project and works the same for 2D and 3D layers.
It is for the screen only — it never changes what marks.

A **Test Grid** lists its layers and sublayers as rows too, under the action. Each row has the eye (the
layer's own show switch — the cells belong to the grid, so a Test Grid layer has no object rows of its own),
the fill square in the colour that layer is drawn with on the cells, and the same right-click options as any
layer row: **Layer color…**, **Enable / Disable marking** and **Delete**. Copy, Paste and Flip are not offered
there, because a Test Grid layer holds no art of its own.

### Copy, paste and reorder

Right-click a layer, group, action, imported file, single object or sublayer and choose **Copy**. The clipboard holds
one thing at a time and keeps it until the next copy — even after FocuZ is closed — so it can be pasted into another
project. The same menu offers **Paste … above**, **Paste … below** or **Paste … into** wherever the copied item
fits:

| Copied | Pastes… |
|---|---|
| Layer(s) | above or below a layer, or into a group |
| Group | above or below a group, or into an action |
| Action | above or below an action |
| File(s), object(s) | into a layer (next to a layer, file or object) |
| Sublayer(s) | above or below a sublayer, or into a layer — a group's own sublayers into a group — in an action of the same type |

A paste is a new copy with its own art, placed exactly where the original sits — nudge it from there. One
**Ctrl+Z** removes it again, art included. 2D and 3D never mix, Goto Actions are not copied, and the fixed
calibration, Z Focus and 2D Grid actions are copied whole. Ctrl+click several layers, files or objects and copy
them together (from 2D actions or from 3D actions, not both): whole layers come as layers, and a file or object
whose layer isn't selected arrives inside a copy of its layer holding just that art. **Ctrl+C** copies the
selection and **Ctrl+V** pastes below the selected row (into it for files and objects); with another kind of
row selected it pastes next to that row's own action or group. A perimeter row takes a paste as part of its
layer. A copied sublayer brings its settings, mode and cut art; a group sublayer that marks one layer points at
the layer in the same position of its new group, and says so when there is none. Ctrl+click or Shift+click several
sublayers of one layer to copy them together. On a rotary action whose Rotary Setup has **Enable sublayers on
layers** switched off, a layer's sublayer can't be pasted onto a layer — paste a group sublayer onto the group instead.

**Move up / Move down / Move to top / Move to bottom** reorder a layer inside its group, a group inside its
action, an action in the sequence, or a sublayer inside its own layer — the marking order follows. Layer, group and
action items gray out at the edges; a sublayer's moves that can't happen are not offered.

## See also

- [Importing Geometry](importing.md) · [The Sequencer](sequencer.md) · [Marking & Tracing](marking-tracing.md)
