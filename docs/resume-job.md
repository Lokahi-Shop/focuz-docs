# Resume Job

A long job stops partway — a power outage, a crash, a Stop press, a tripped door, or you stop it on purpose. The
**Resume Job** action starts the job again from where it stopped, or from any slice, pass or action you choose,
instead of from the beginning.

!!! danger "Improper use of Resume Job can cause motion crashes"
    A resumed job does not begin with the moves the full job begins with. If X, Y or Z is not where the job
    expects it, the first move of the resumed part starts from the wrong place — into the part, a fixture or
    the end of an axis. Read [Where the machine must be](#where-the-machine-must-be) before you press Run, and
    check every card FocuZ shows on the way.

!!! warning "Nothing can detect a part that moved"
    FocuZ knows where the axes are. It cannot know that the part shifted in its fixture, was taken out and put
    back, or turned in the chuck. If the part moved, line it up again before you resume.

## Before you need it

- **Note the slice or pass number when you pause.** The Pause, Stop and Cancel lines in the log name the step
  that was just completed, and the log lists every completed slice and pass (see [The log](#the-log)). With that
  number you can always start the job by hand, even when nothing else is left.
- **If you jog away after stopping a job, jog back before you resume.** A job started from **Last stop / cancel**
  or **Locate** begins where the machine stands. The Resume Job action shows the machine position at the moment
  the run stopped, so you can jog back to those numbers.
- Leave **Back up the job at Run** on (the default, in [Preferences](projects-files.md#preferences-edit-preferences))
  if you run jobs with unsaved changes. After a power loss, the backup is the job the record belongs to.

## Adding the action

Choose **Resume Job** in the action picker's **Sequencer** group (or in an action's type list). It is not a step
of the job:

- it sits in its own card **above** the action list, and there is only ever one;
- it runs nothing itself — it tells **Run** where to begin;
- it is **never saved** with the project, copied, or stored in the Library;
- it **removes itself** when the run it started completes. To keep it, untick **Delete this action when the job
  completes** on the card; it then stays at the same start position, and FocuZ remembers the choice. If the run
  stops again, it stays and points at the new stopping place. A resumed run that is stopped before its first step
  (at a card, during the moves back, or in a ticked setup action) leaves the action at the start position it had;
- **Delete** on the card removes it — delete it to run the whole job.

When a run did not finish (FocuZ or the PC stopped, or a controller dropped out), a one-line bar appears above
the action list the next time that job is open: **Add Resume Job** adds the action for it. If the unfinished run
belongs to another job, the bar offers **Open job** instead. **Dismiss** stops the bar for that run; you can
still add the action by hand.

## Start from: three ways

| Start from | What it is | Is the machine moved? |
|---|---|---|
| **Recorded** | Where an interrupted run stopped: a run that never closed (power loss, crash), or one that ended because the motion controller or the laser controller dropped out. Kept on disk, so it survives a restart. | Yes, on a job that moves an axis: in confirmed stages, then checked (below). |
| **Last stop / cancel** | Where the last run of this session stopped — a Stop, a Cancel, an error, a door trip. Kept in memory only: it is gone when FocuZ closes. | No. |
| **Locate** | A start position you pick yourself. | No. |

Only the ways that apply are offered. If FocuZ was closed after a stop, the stop position is gone — use the
log's last "Completed" line and **Locate**.

### The start position

The card shows where the job will start, for example *Action 3 (3D Slice) ▸ Layer 1 ▸ slice 413 of 800*.
**Change…** opens the picker: choose the action, then the layer or sublayer inside it, and type the **slice** or
**pass** number. A number that step does not exist at (a sublayer that only runs every 5th slice, say) moves to
the nearest one that does, and the picker shows the step it will use. When the start lies inside a **Goto** loop,
the picker also asks which pass of the loop it is.

A start position can be:

- an **action** — the job starts at that action;
- a **pass** of a 2D Import, 2D Cut, 3D Cut or 3D Shadow layer, or a **slice** (and the pass within it) of a 3D
  Slice layer;
- a **sublayer** step after a pass or slice — a Mark or Cut sublayer's own pass, or a Jog / Terminal sublayer;
- on a **rotary** action: a **revolution** and the **split** in it (see [Rotary jobs](#rotary-jobs)).

Calibration actions and the Test Grid can only be started from their beginning.

### The interrupted step

When a run stopped in the middle of a step, the card asks what to do with it:

- **Mark it again** (the default) — the step runs again from its start;
- **Start at the next step** — the step is taken as done.

A step is one pass, one slice pass, or one rotary split. The default for new Resume Job actions is in
Preferences ▸ Resume. A Jog sublayer that was cut short is never sent again: FocuZ finishes it to the position
it was going to, then carries on with the step after it.

After **Pause** and then **Cancel** there is normally no interrupted step: a pause takes hold between steps, so
the resume starts at the next step and the card does not ask.

### Setup actions that are skipped

Starting partway skips the actions before the start. The card lists the skipped setup actions — Home, Lens
Change, Go to Position, Command, the Return actions, Rotary Jog — each with a tick box, none ticked. A ticked one
runs first, in job order, before the resumed part. Tick what the resumed part needs (a Command action that
switches air assist on, for example).

## Where the machine must be

### Last stop / cancel and Locate: not checked

The card says so: **Not checked: the job starts where the machine stands. Make sure X, Y and Z are where the job
left them.** FocuZ sends no move and makes no position check. Before Run:

- put X and Y where the job had them;
- put Z at the height the start step needs. If the steps you skip contain Jog sublayers (a Z step after every
  slice, for example), the card adds up what they move — *The skipped slices move Z by −0.618 mm from where this
  action began* — so you know where Z belongs;
- if you jogged away after the stop, jog back to the position the card shows.

### Recorded: moved in stages, then checked

A job that moves no axis is not moved and not checked. Otherwise FocuZ takes back every axis the job moves, and
whenever X or Y has to move, Z is raised first so X and Y never travel at focus height. Each stage shows a card
with the exact move and waits for **OK**; **Cancel** on any card stops the run and leaves the action in place.

1. **Z up** to the [Z Safe Position](hardware-setup.md#laser-setup-device-laser-setup) — only when X or Y has to
   move and Z is below it. Z is never moved down here.
2. **X / Y** to the recorded position.
3. **Z** to the recorded height. The card says which way and how far.

Then every one of those axes is checked against the record, to 0.01 mm. If one is off, a card lists the
difference and asks whether to run anyway or cancel.

Because these are moves to exact machine positions, the axes must be **homed**, exactly as for a Go to Position
action — Run stops with the usual homing prompt if one is not. When the lens needs activating first, the lens
card offers **Home Z** only: it does not jog Z to the lens's focus, which would bring Z down before X and Y are
back. Home Z, then press Run again.

The lens must be the one the run used. With a different lens selected, Run refuses the Recorded way: select
that lens, tick a skipped Lens Change so it runs first, or use Locate.

!!! note "After an outage the machine may have lost its position"
    A motion controller that lost power no longer knows where it is: home it before you resume. Homing changes
    nothing about where the job's positions are — they are machine positions.

### Return to Start in a resumed job

A **Return to Start** action in a job resumed from **Recorded** or **Last stop / cancel** goes to the start of the
*original* run, not to where the resumed run began. The card shows that position.

## If the job changed since the run

A resume works on the job as it is now. Changing power, speed or other settings and then resuming is fine. A
change that moves what a number means — slice or pass counts, Slices/mm, Run every, group or Goto repeats, a
model that was replaced, edited or moved, a rotary split plan — is flagged on the card: check the start position
before Run. If the start position no longer exists in the job, Run says so and asks you to pick it again.

## Rotary jobs

On a rotary action the start position is a **revolution** (and, with more than one settings block, the block) and
the **split** in it. The picker lists the revolutions as the job runs them. A split is one step: everything marked
while that split is under the lens.

Resume adds no rotary move of its own. Once the rotary zero is right, the job's usual approach takes the part to
the start split, from the marking side, as it does for the first split of any revolution.

A job that stopped because a rotary move did not finish is resumed the same way: the start position is the split the
rotary was turning to. Fix what stopped the move and check where the part stands first.

The rotary zero is the part FocuZ has to get right:

- **The laser controller stayed connected** since the stop — nothing to do.
- **FocuZ was restarted or the connection dropped, but the laser controller kept its power** — FocuZ puts the
  rotary zero back from the record. Nothing is asked.
- **You set the rotary zero, or homed the rotary, after reconnecting** — FocuZ uses that zero. Nothing is asked.
- **The laser controller lost power**, or the rotary moved since the record was written — a card shows the angle
  the part should be at. **OK** means the part has not turned since the run stopped; FocuZ takes it as standing
  there for the job. With a home sensor enabled the position keeps its **~** afterwards, until you home or press
  **Set Zero**. If you are not sure, **Cancel**, line the part up the way you normally do — mark, trace, align — set
  the rotary zero, and start the job with **Locate**.
- **A Home row of the resumed run turned the rotary but could not put its zero back** — the row's card says that
  the recorded position no longer applies. If the controller has been reconnected since the recorded run, the next
  action that turns the rotary stops and asks you to line the part up.

FocuZ does this before the first action of the resumed run that turns the rotary: a rotary action or a Rotary Jog.

## Time and Trace

With a Resume Job action in place, the Sequencer's time and the progress bar cover the part that will run.
**Trace** shows the job from the start action on. A resumed run does not adjust the learned time estimate.

## Job backups

When you press **Run** on a job with unsaved changes (or one never saved), FocuZ first keeps a copy of the job
as it is at that moment. After a power loss that copy — not the older file on disk — is the job the record
belongs to.

- **File ▸ Open backup jobs** lists the kept jobs, newest first, with how each run ended. Runs that did not
  finish are highlighted. A backup opens as an **unsaved, untitled job**: Save asks where to put it.
- **Preferences ▸ Resume** has the switch, how many runs to keep (the last 5 by default, 1 to 20), the space in
  use and **Clear runs**. The number counts runs, not backups: a run counts with or without a backup. The most
  recent unfinished run of each job is kept outside that number until it is resumed, dismissed or cleared.
- With the switch off, Run starts sooner on a large job — and a job with unsaved changes has no Recorded resume.
  **Locate** still works on whatever job is open.
- A project with no unsaved changes needs no backup: the saved file is the job.
- The backups live in `%AppData%\FocuZ\run-backups`. That folder is **not removed when FocuZ is uninstalled**.

## The log

Each completed step writes a line: the action, the layer, the slice or pass number, and — with a motion
controller connected — the machine Z, the lens and fixture offset, and the Z measured from the lens:

`Completed: Action 3 · Layer 1 · slice 412/800 — machine Z -41.838, lens + fixture offset -41.220, LPos Z -0.618`

The Pause, Stop and Cancel lines repeat the last completed step. This is the record to fall back on when a stop
position was lost: read the number, add a Resume Job action, choose **Locate**, and type it in.

## See also

- [The Sequencer](sequencer.md) — actions, Goto loops, sublayers
- [Marking & Tracing](marking-tracing.md) — Run, Pause, the homing prompt
- [Motion, Homing & Terminal](jog-terminal.md) — jogging, saved positions
- [Rotary Marking](rotary.md)
- [Projects & Files](projects-files.md) — Preferences, the File menu
