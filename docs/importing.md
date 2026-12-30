# Importing Geometry

FocuZ imports both 2D art and full 3D models. 3D models are sliced into layers for depth-aware marking.

## Supported formats

| Kind | Formats | Notes |
|---|---|---|
| 2D vector | **SVG, DXF, AI, EPS, PDF** | Lines/curves to mark or fill. EPS means an EPS saved by Illustrator. See [What is not imported](#what-is-not-imported). |
| 3D solid | **STEP / STP** | True solids (via the built-in 3D engine). Imports at the model's exact size; curves come in to within 0.01 mm. |
| 3D mesh | **STL, OBJ, 3MF** | Triangle meshes. |
| Depth map | **PNG, TIFF, JPG, BMP, GIF, EXR, PFM** (WebP, HEIC with the Windows codec) | A grayscale height image, turned into a 3D model in 3D actions. See [Depth Maps](depth-maps.md). |

Text and placed images inside a 2D file are not imported — see
[Text and images](#text-and-images). Each 2D format also has things it does not bring in — see
[What is not imported](#what-is-not-imported).

A layer takes the files that match its action: 2D actions import 2D art, 3D actions (3D Slice, 3D Cut, 3D Shadow)
import 3D models. Picking the other kind (for example with **All Files** in the file dialog) shows a message and
imports nothing.

## Importing 2D art

Add a **2D Import** action and choose your file.

- **Multi-layer files** — if the file has multiple layers, FocuZ asks whether to **flatten** them into one
  or keep them **separate**. Separate layers land exactly where they sit in the file — the whole file is placed by
  the registration point, so the layers stay lined up on top of each other.
  Pick **which layers** come in: all are selected at first; click picks one, `Ctrl`+click toggles,
  `Shift`+click picks a range, `Ctrl+A` picks all. Picked **separate** layers still land where they sit in the
  whole file — as if every layer came in and you deleted the rest.
  A layer that is hidden in the file is listed as ***Name* (hidden)** — it imports with the rest, switched off
  (see [Hidden layers](#hidden-layers)). Art that sits in none of the file's layers is listed as **(no layer)**.
- **Registration point** — choose the reference point used to position the art (a 9-point grid for 2D).
- **Position / Size / Rotation** — place and scale the art on the [canvas](canvas.md); link or unlink X/Y
  scaling.
- **Border** — optionally load a closed path as a **clipping boundary** so marks stay within it.

!!! tip "Fills need closed paths"
    A [fill](sequencer.md#fill-types) can only fill a **closed** shape. If a fill looks empty, the path
    probably isn't closed — check it in your design tool, or adjust the closed-path tolerance in
    [Hardware & Device Setup](hardware-setup.md). A layer whose art has no closed path keeps its **Fill**
    box greyed out until it does; a 2D Grid's second layer and a group sublayer follow the art they fill.

## Hidden layers

A layer that is hidden in your design tool **still imports** — but it arrives switched off, so it can never
mark the part by surprise:

- Its **eye is closed**: it is not shown on the canvas.
- Its **marking is disabled**: it does not mark until you right-click it in the
  [layer tree](canvas.md#the-layer-tree) and choose **Enable marking**. Enabling marking does not open the eye —
  click the eye to see the layer. (A layer that marks while its eye is closed carries the tree's warning triangle.)

Where the hidden layer lands depends on how you import:

| Import | A hidden layer becomes |
|---|---|
| **Separate layers** | Its own layer, gray in the tree. |
| **Flattened** into one layer (also a 2D Grid) | Its own file row inside that layer, gray in the tree. |

The import is **placed by the art that is not hidden**. A hidden layer keeps its position relative to the rest,
but it never changes where the visible art lands. After a flattened import the visible art is selected, so the
**Size** and **Location** boxes show it; with the whole layer selected they measure everything in the layer,
hidden rows included.

**Preferences ▸ Import ▸ Enable marking on imported hidden layers** (off by default) brings hidden layers in
with marking **enabled** instead — still with the eye closed.

What counts as a hidden layer:

| File | Hidden means |
|---|---|
| SVG | A top-level layer group with `display: none` or hidden visibility — on the group itself or through a style-sheet class. |
| DXF | A layer that is **off** or **frozen**. |
| AI, PDF | A layer with its eye off. |
| EPS | Nothing — an EPS carries no layers, and a layer hidden when it was saved is not in the file at all. |

- A layer that is visible but set **not to print** (or not to plot) is a visible layer.
- Hidden things that are **not layers** are not imported: a hidden shape, group or sublayer inside a layer, and a
  DXF entity marked invisible.
- A file imported as a **perimeter** or as a **cut path** uses its visible layers only.

## Preparing AI and SVG files

A little preparation in your design tool makes vector imports land exactly as designed.

### Convert text to outlines

**FocuZ imports vector paths, not fonts.** Live text in an AI or SVG file — text still bound to a
font — is not imported, and there are no plans to render fonts inside FocuZ: substituting an
installed font for the designer's font would mark the *wrong* shapes with full confidence, which
is worse than leaving them out. Convert text to paths before exporting:

- **Illustrator:** select the text → **Type ▸ Create Outlines** (Ctrl/Cmd+Shift+O).
- **Inkscape:** select the text → **Path ▸ Object to Path**.

If imported art is missing its lettering, this is almost always why.

### Text and images

When a file holds text, FocuZ says so as it imports: **Continue** brings in the rest of the art, **Cancel**
imports nothing so you can convert the text first. Placed images are called out the same way — images are not
imported. If the file holds nothing else, the message says that too. The log records how many text objects and
images were left out.

### Saving AI, PDF and EPS files

- **AI and PDF** — FocuZ reads the art from the file's page, with its layers. Save with **Create PDF Compatible
  File** turned on (Illustrator's default, in the options that follow **Save As**): a file saved without it holds
  no readable art, and FocuZ tells you to save it again. **Use Compression** and **Embed ICC Profiles** can be on
  or off.
- **What an AI file's page carries** — its **top-level layers**, by name, and whether each is hidden. It does not
  carry sublayers as layers of their own, object names, or anything that was hidden inside a visible layer. To
  keep art separate in FocuZ, put it on its own top-level layer before saving.
- **Illustrator 8** files import with their layers.
- **EPS** files import as one flat set of art. EPS import is built for files **saved by Illustrator**. An EPS
  written by another program may import only in part, or not at all — save it as SVG, DXF or PDF instead.
- A shape that has both a fill and a stroke imports as **one** object.
- A password-protected PDF cannot be read.
- A PDF whose page is stored with **LZW** or **run-length** compression (some older exporters) cannot be read.
  Re-save it from a current program.

### Flatten before export

Flattening (Illustrator: **Object ▸ Flatten Transparency**, or **Object ▸ Expand / Expand
Appearance**) bakes advanced constructs down to plain paths — which is exactly what a laser
needs:

- **Clipping masks** are applied: geometry is genuinely cropped to the mask, so hidden portions
  can't come back on import.
- **Symbols, brushes, patterns and effects** become real geometry at their placed positions.

Files saved as **Illustrator 8** (the version EZCad2 requires) are largely flattened by the
save-down itself, which is why EZCad2-era art usually imports cleanly.

### What is not imported

FocuZ brings in **paths**. These are left out, whatever the format:

| Left out | What to do |
|---|---|
| **Text** that is still bound to a font | [Convert it to outlines](#convert-text-to-outlines). |
| **Placed images** | Trace them to paths in your design tool. |
| **Clipping masks** — FocuZ does not crop art to a mask, so clipped art comes in **whole** (an SVG `clipPath` or `mask`, a clip in an AI / PDF / EPS) | [Flatten](#flatten-before-export) before saving. |
| **Patterns, markers, gradients and effects** | Expand them to paths before saving. |
| **Line weight and color** as an appearance — a path marks as a line, whatever its stroke width | Outline the stroke if the width matters. |

And by format:

- **SVG** — a `symbol` is imported only where a `use` places it.
- **DXF** — read as a text (ASCII) DXF; a **binary DXF** or a **DWG** has to be saved as text DXF first. Lines,
  circles, arcs, ellipses, polylines, splines and block references import. **Hatches, solid fills,
  dimensions, leaders and points** do not, and neither does text. External references and paper-space entities are
  skipped, as described under [Curves come in as drawn](#curves-come-in-as-drawn).
- **EPS** — files saved by Illustrator; see [Saving AI, PDF and EPS files](#saving-ai-pdf-and-eps-files).

The log records text, images, paths beyond the artboard, external references and paper-space entities that
were left out. DXF hatches, solid fills, dimensions, leaders and points are skipped without a note.

### Artboards

From an **AI or PDF** file FocuZ imports the **artboard's art**: paths entirely outside the artboard are
skipped, and the count is recorded in the log ("*N paths beyond the artboard were not imported*") so a missing
element is never a mystery. Artists commonly park scratch material on the pasteboard — that
material stays out of your job.

- Art **crossing** the artboard edge imports whole by default. The Preferences ▸ Import option
  **"clip art crossing the artboard closed at its edge"** cuts it at the boundary instead,
  resealing closed shapes along the edge (note the sealed edge marks as a line).
- A file with **several artboards** asks which one to import.
- **Illustrator 8** files and **EPS** files carry no artboard FocuZ can use — all of their art imports.

### Sizes and units

AI files import at true size (Illustrator's points convert to millimeters). SVG files with real
units (mm/cm/in/pt) import exactly; pixel-based SVGs use **Preferences ▸ Import ▸ SVG px
scale** — *Auto* reads 96 dpi (the web standard) unless the file identifies itself as an
Illustrator export (72 dpi), or force either value.

### Curves come in as drawn

FocuZ keeps the file's geometry rather than redrawing it. Circles, ellipses and arcs import as
**true curves**: an SVG `<circle>`, `<ellipse>`, rounded `<rect>` or path arc command, and a DXF
CIRCLE, ARC, ELLIPSE (a partial one keeps its start and end) or polyline bulge. A 50 mm circle
measures 50.000 at any angle, and its marking follows the real curve. SVG `skewX` / `skewY`
transforms are honoured. Curves drawn **with Béziers** in the design tool (an Illustrator circle,
every AI / PDF / EPS curve) stay Béziers — that is what the artist drew.

DXF files also bring in:

- **Splines**, read from their knot vector; a spline given by fit points only is drawn as a smooth
  curve through them.
- **Block references** (INSERT), placed with their scale, rotation, mirror and arrays, nested blocks
  included. External references (XREF) live in another file and are not imported — the log says so.
- **Drawing units** (`$INSUNITS`): inches, feet, centimetres and the rest convert to millimetres. A
  file that states no unit is read as millimetres, with a note in the log.
- **Model space only**: entities placed on a paper-space layout are skipped, with a note in the log.

!!! note "Projects and curves"
    Projects saved by this version carry the new curve type and open in this version or newer.

## Importing 3D models (slicing)

Add a **3D Slice** action and import a STEP/STP or mesh file. FocuZ switches to the 3D canvas and slices the
model into layers for marking.

- **Registration** — position the model in the work area (a 27-point grid for 3D).
- **Sizing & Z position** — scale the model and set where it sits along Z (for rotated models see
  [Rotating](canvas.md#rotating)).
- **Perimeter** — an optional boundary around the model's footprint (Import / Hull / Circle / Square) —
  see [3D perimeters](sequencer.md#3d-layers-the-perimeter).
- **Fill-Through** — whether the bottom slice is marked.
- The **slice count** follows the model's depth and your settings.

!!! note "Open meshes"
    STL/OBJ/3MF meshes are checked on import. If a mesh isn't closed ("watertight") — it has holes, or
    faces that share an edge with more than one other face — FocuZ says how many and offers to repair it:

    - **Repair and import** merges coincident corners, joins open edges within 0.01 mm, removes doubled
      faces, caps each hole and makes the faces consistent. A through-hole whose wall faces are missing is
      bridged with a wall, so it stays a hole; a pipe end keeps its bore. The file on disk is not changed.
      If some edges still can't be closed, FocuZ tells you what remains and suggests repairing the model
      in your modeling tool and importing it again (you can still **Import anyway**).
    - **Import as-is** brings the model in unchanged.
    - **Esc** cancels the import.

    Whatever stays open is highlighted in **orange** on the design canvas, so you can see where the model
    may not mark as expected; the highlight disappears once the mesh is closed. Modeled through-holes (a
    sealed tunnel, a torus) are closed surfaces and are never flagged or touched. **STEP** files get the
    same check: a true solid reads closed, and the rare face that could not be meshed gets the same offer.

    OBJ faces with any number of corners import complete, and a 3MF keeps its units and the placement of
    every part on the plate. A 3MF that stores its model across several parts in the file, as meshy.ai
    exports do, imports like any other. Very large models (millions of triangles) can take a minute to
    import.

!!! note "STEP size and curves"
    A STEP model imports at its **exact** size — the Size fields show the model's true dimensions (a 49 mm
    disc reads 49, not the width of the polygon that draws it). Its curved faces come in to within
    **0.01 mm** of the true surface. That matches the default **Curve Tolerance** 2D arcs use, so at the
    default a STEP circle and an SVG circle of the same size mark the same. The 0.01 mm for STEP is fixed;
    it does not follow a changed Curve Tolerance.

### Cutting a model (Edit Model)

Right-click a 3D model in the layer tree and choose **Edit Model…** to cut it with two planes, the same way a
depth map is cut. It works in 3D Slice, 3D Cut and 3D Shadow layers.

- **Low** rises from the bottom: everything below it is cut away. Use it to remove a base plate, for example,
  so the layer only marks the relief above it.
- **High** drops from the top: everything above it is cut off, leaving a flat top.
- Drag the two handles on the slider, or type a height in mm in the **Low** and **High** boxes. Heights are
  measured from the model's lowest point. The backdrop of the slider shows where the model's surface is, which
  makes a flat base easy to find.
- The planes are **level with the bed**, however the model is turned.
- What is kept **does not move**. After cutting from the bottom, the model's new base sits above where the old
  one was; move it down with **Location Z** if you want it on Z 0.
- Cutting from the top lowers the top, so a 3D Slice layer gets fewer slices of the same thickness. Cutting from
  the bottom leaves the slice count as it is.
- **Reset** brings the whole model back. **OK** keeps the cut as one step you can undo with `Ctrl+Z`;
  **Cancel** or `Esc` puts the model back as it was.

The whole model is kept in the project, so you can open **Edit Model…** again later and move the planes or take
the cut away. If you turn the model after cutting it, the cut turns with it; the next time you move a handle,
the whole model is cut again, level with the bed as it sits then.

How slices are marked (Z order, per-slice sublayers) is covered in
[Marking & Tracing](marking-tracing.md#3d-slice-marking).

## Importing depth maps

A grayscale depth map imports into a 3D Slice, 3D Cut or 3D Shadow action as a closed 3D model: white is the top,
black the bottom of the depth you type, and transparent pixels are left out. Right-click it in the layer tree
for **Edit Depth Map…** (cut it from the top or bottom, invert, smooth, change the sampling resolution, replace the
image). Everything is on the [Depth Maps](depth-maps.md) page.

## Tips

- Check **units/scale** on import — confirm the imported size on the canvas grid before marking.
- Re-importing the same file is supported; FocuZ can relink originals when you reopen a project (see
  [Projects & Files](projects-files.md)).

## See also

- [The Canvas](canvas.md) — placing and transforming imports.
- [The Sequencer](sequencer.md) — fills and marking parameters.
- [Marking & Tracing](marking-tracing.md) — running a 2D or 3D job.
