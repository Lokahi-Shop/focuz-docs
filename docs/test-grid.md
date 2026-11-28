# The Test Grid

Every material marks differently, and the fastest way to dial in settings is to see them side by side.
The **Test Grid** marks a grid of filled squares while **sweeping parameters across the grid** — for
example power rising left to right and speed rising bottom to top — so one coupon shows you every
combination at once. Engraved labels record which value produced which square.

Add it from the Sequencer: **Add Action → Calibration → Test Grid**.

## The grid

The **Grid** section defines the coupon:

| Setting | What it does |
|---|---|
| **Rows** / **Columns** | How many squares in each direction. |
| **Width** / **Length** (mm) | The size of each square. |
| **Spacing** (mm) | The gap between squares. |
| **Location X** / **Y** (mm) | Where the grid's **registration point** sits, measured from the design origin — the same point the canvas registration square selects for art (centre by default, or a corner or edge). A new grid is centered: **0, 0** with the centre point. |

The grid appears on the canvas immediately, centered on the active lens's work offset, and redraws live
as you change the fields.

To move the grid, type a **Location** (red until Enter or clicking away, then the grid moves so that point
lands on your value) or nudge it with the arrow keys (the same steps as nudging art — the Location boxes
follow the nudge). A new or opened Test Grid starts with its first layer selected in the layer tree, so the
arrow keys and the registration square are ready straight away. Picking another point on the registration square only
changes what the Location reads; the grid stays put. The labels move with the grid, it stays where you put it
when you run or trace, and the position is saved with the project.

## Layers and parameter sweeps

The action starts with one layer; **+ Layer** adds more. Each layer carries the usual
[marking parameters](sequencer.md#marking-parameters) and [fill settings](sequencer.md#fill-types) —
every square marks each enabled layer in turn, and the fill type, spacing, and angle stay the same
across the whole grid. What *changes* from square to square is up to the sweep controls:

Each layer is also a row in the [layer tree](canvas.md#the-layer-tree), under the Test Grid action: its eye
shows or hides that layer's fill on the cells, the small square shows the colour it is drawn in — the layers
take the same palette colours as every other layer, so two of them are easy to tell apart on the canvas — and
the row's right-click menu offers **Layer color…**, **Enable / Disable marking** and **Delete**.

**Delete** works on any layer, the first included, as long as another layer is left — a Test Grid always keeps
at least one. The layers that remain are renumbered from Layer 1, so the labels' `L1`, `L2` prefixes follow the
new order. A deleted Test Grid layer is not brought back by Undo.

Next to **Speed**, **Power**, **Frequency**, **Q-Pulse**, and **Passes** sits an **axis selector** (Q-Pulse only
while **Enable pulse width** is on in [Laser Setup](hardware-setup.md#fiber-pulse-settings); a Q-Pulse sweep saved
in a grid waits, unused, while it is off):

- **⊘** — fixed: every square uses the value in the parameter box.
- **X** — sweep across **columns**: the parameter box is the value for the **leftmost** column, and an
  **end-value** box appears for the **rightmost** column. Values step evenly in between.
- **Y** — sweep across **rows**, from the **bottom** row (parameter box) to the **top** row (end value).

Sweep as many parameters as you like — put one on X and another on Y to cover a two-dimensional space
in a single mark. Q-Pulse and Passes sweep in whole numbers; a Q-Pulse sweep is set aside while **Enable pulse width** is off.

Every value a sweep uses, start and end, is held to the same limits as the parameter itself: Speed and Frequency to
the [limits in Laser Setup](hardware-setup.md#speed-and-frequency-limits), Q-Pulse to 1 – 1000 ns, Power
to 0 – 100 %, and Passes to 1 or more. An end-value box turns red while you type and takes the value on
**Enter** or when you click away; if what you typed is not a number it goes back to the value it had.

[Variation](sequencer.md#variation) works inside a Test Grid too: with a variation parameter enabled,
its second range value gets its own axis selector, so you can sweep the variation range across the grid.
Layers can also carry [sublayers](sequencer.md#sublayers), whose parameters get the same sweep controls.

The whole grid — size, position, layers, sweeps and labels — is saved with the project.

## Labels

A grid is only useful if you know which square is which. Click the **Labels** header to expand the
section:

| Setting | What it does |
|---|---|
| **Size** (mm) | Text height of the labels. |
| **Fill** | Engrave the label text filled instead of outline-only. |
| **Decimals** | The most decimal places a value shows, **0** to **3** — trailing zeros are dropped, so `25.50` reads `25.5` and `800.00` reads `800`. |
| **X Grid** | The swept values below each **column**. |
| **Y Grid** | The swept values beside each **row**. |
| **Units** | The last value of each sweep ends with its unit — `3000 mm/s`, `75%`, `200 kHz`, `20 ns`, `3 passes` — so the axes read without separate name labels. |
| **Static** | The fixed (un-swept) parameters above the grid as `Name: value`. |
| **Static columns** / **Static rows** | Shown while **Static** is on: lay the static block out as one **column per layer** (the default, full names) or one **row per layer** with short names — `S: 800 \| P: 30 \| F: 30 \| Q: 20 \| Pass: 1`. |
| **Fill data** | One line per layer that fills, standing to the right of the Label: the fill type's first three letters, then `Space:` line spacing, `A:` fill angle and `AR:` the auto-rotate step or `off` — `Bid \| Space: 0.016 \| A: 0 \| AR: off`. A layer with no fill gets no line. |
| **Label** | Your own free text along the right edge — the material name, lens, date, anything. |

With several layers or sublayers, the static block splits into one column per source — `L1` for layer 1,
`L1|S1` for its first sublayer — (or one row per source with **Static rows**, the first source on top), and
each sweep's first value starts with its source (`L2 800 … 3000 mm/s`). A variation sweep starts with its
name (`VarSpd 800 …`), since its unit alone would read like the base parameter's.

Labels show on the canvas as you toggle them — if a trace is running it restarts to show the change. **Size** and
the **Label** text turn red while you type; press Enter or click away to apply. Labels are **engraved together with
the grid**, using the **first layer's** Speed, Power, Frequency, and Q-Pulse in a single pass.

## Running it

**Preview** traces the grid outline and labels with the red light so you can check placement on the
part first — see [Marking & Tracing](marking-tracing.md). **Run** marks every square with its swept
values, then the labels. Inspect the coupon, pick the square you like, and read its settings straight
off the engraved labels.

### A square's settings in the Library

The square under the pointer shows a thin outline on its edge, so you can see which one you are on.
Right-click a square on the canvas and choose **Open in Library**. The [Settings Library](library.md)
opens with that square listed in its **Current file** column as a **2D Import** action — every layer and
sublayer of the grid with the swept values worked out for that row and column, exactly as the square was
marked. From there, **Save as Template…** keeps it as a 2D Import recipe you can apply to real artwork,
and a template picked on the left compares against it (the **✓** / **≠** markers). The entry is a view:
its values can't be edited there and nothing can be added to or removed from it. It follows the grid
while the Library is open and is cleared when the Library is closed — right-click another square to send
that one.

!!! tip "A good first sweep"
    For a new material, start wide: sweep **Power** 20→80&nbsp;% on X and **Speed** 200→2000&nbsp;mm/s
    on Y over a 5×5 grid. Mark it, pick the best-looking cell, then run a second, narrower grid around
    those values.

## See also

- [The Sequencer](sequencer.md) — parameters, fills, variation, and sublayers in depth.
- [Finding focus (Z Focal Distance)](lenses-corrections.md#finding-focus-the-z-focal-distance-test) — dial in the
  focal height before dialing in settings.
