# DaVinci Resolve (CT)

A Loupedeck CT profile for DaVinci Resolve 21 on macOS. It uses only Resolve's **default**
keyboard shortcuts, so it needs no plugin, no script and no custom keyboard preset.

## Setup

1. Import the profile and select it in the PROFILE dropdown. On macOS LoupixDeck can't link a
   profile to an app, so it won't switch to this profile by itself.
2. Grant LoupixDeck **Accessibility** permission (System Settings › Privacy & Security ›
   Accessibility). Without it, key presses do nothing.
3. Optional: turn on "Use F1, F2, etc. keys as standard function keys" if F9–F12 trigger macOS
   features instead of Resolve edits.

## Round buttons: Resolve pages

| 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| Media | Photo | Cut | Edit | Fusion | Color | Fairlight | Deliver |

Each button sends Resolve's page shortcut (⇧1 to ⇧8), shows that page's layout on the deck and
lights its own button. On the Fusion page, Resolve sends keys to the panel under the mouse pointer;
if a button doesn't leave Fusion, move the pointer off the Fusion viewer or node editor.

## Labelled keys

| Key | Action | | Key | Action |
|---|---|---|---|---|
| Home | Edit layout | | ▲ A | Previous edit / clip / photo |
| Undo | ⌘Z | | ▼ B | Next edit / clip / photo |
| Keyboard | Redo ⇧⌘Z | | ◀ C | Back one frame |
| Enter | Return | | ▶ D | Forward one frame |
| Save | ⌘S | | E | Esc |
| Fn L / Fn R | Fn layer | | | |

## Layouts

| Page | Keys | Dials |
|---|---|---|
| Media | Import, New Bin, Import Timeline, Play, In/Out, Marker, Poster Frame, Select All, Cinema Viewer | Frame, Shuttle, Clip · In/Out, Marker, Undo |
| Photo (2 pages) | 1–5 stars, clear stars, Good/Reject, rotate, flip, Capture, Reset Photo, Remove FX | Photo, Rotate, Flip · Tag, Zoom, Undo |
| Cut (2 pages) | Play, In/Out, Source/Timeline viewer, Insert, Overwrite, Append, Place on Top, Split, Ripple Delete, Marker, Snapping, Dynamic Trim, Clip Duration, Loop | Frame, Edit Point, Nudge · Zoom, Marker, Volume |
| Edit (2 pages) | Play, In/Out, Mark Clip, Select, Blade, Trim, Split, Ripple Delete, Lift, Marker, Snapping, Insert, Overwrite, Replace, Place on Top, Trim Start/End, Linked Selection | Frame, Edit Point, Nudge · Zoom, Marker, Volume |
| Fusion | Play, Add Tool, View Left/Right, Pass Through, Lock, Update, Open Group, Show Controls, Fit View, Copy, Paste | Frame, Range, Start/End · Shuttle, Viewer, Undo |
| Color (2 pages) | Play, Prev/Next Clip, Grab Still, Serial/Parallel/Layer/Outside node, Node On/Off, Bypass, Wipe, Highlight, Reset, node navigation | Clip, Node, Zoom · Frame, Marker, Grade |
| Fairlight | Play, J/K/L, In/Out, Marker, Split, Trim Start/End, Zoom Fit | Frame, Edit Point, Volume · Zoom, Marker, Nudge |
| Deliver | Play, In/Out, Clear and Go to In/Out, Prev/Next Edit, Marker, Zoom Fit, Cinema, Save | Frame, Edit Point, Shuttle · Zoom, In/Out, Undo |

The centre wheel jogs frame by frame; pressing it plays and stops. Tapping a dial's label on the
side strip does the same as pressing the dial.

## Toggle keys

Snapping, Linked Sel, Bypass All, Wipe Still, Highlight and Highlight BW fill with the page colour
while they are on. LoupixDeck can't read Resolve's state, so it counts presses: Snapping and
Linked Sel start lit (Resolve's defaults). If you toggle one in Resolve with the keyboard or a menu,
toggle it once more there to bring the key back in step.

## Fn layer

Hold either Fn key to give these keys a second action:

| Key | With Fn |
|---|---|
| Mark In / Mark Out | Go to In / Go to Out |
| Marker | Add marker and open its dialog |
| Mark Clip | Select clip under the playhead |
| Insert | Ripple Overwrite |
| Overwrite | Fit to Fill |
| Frame dial | Turns one second at a time |
