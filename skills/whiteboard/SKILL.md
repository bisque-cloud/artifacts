---
name: whiteboard
description: Draws a clear, readable Whiteboard on Bisque — boxes, sticky notes, frames and arrows that line up, keep their text inside, and still make sense after someone drags them — then looks at the result before handing it over. Use when asked to make, draw, sketch, lay out, tidy, or fix a whiteboard, board, diagram, flowchart, architecture diagram, mind map, user flow, or sticky notes on Bisque, including Excalidraw-style, Miro-style or FigJam-style boards and any bisque.cloud board link.
---

# Whiteboard

A Whiteboard is an Artifact made with `spec: "bisque-canvas/v1"`: an infinite
board that people edit live and that you draw on through the Bisque MCP
server. The `artifacts` skill covers credentials, sharing and the tool calls
themselves. This skill is about drawing a board a person can read at a
glance, and checking it before you say it is done.

The board's editor is Excalidraw 0.18.1. You do not send Excalidraw elements:
you send simple shapes, and the editor converts them the first time someone
opens the board after you send them. That conversion decides most of what the
board looks like, so the rules below follow from what it does.

## 1. What you can and cannot set

`create_artifact` (with `board.shapes`) and `edit_board` take shapes keyed by
ids you choose. Each shape is exactly these fields and nothing else — an
unknown field is refused:

| Field    | What it does                                                                                |
| -------- | ------------------------------------------------------------------------------------------- |
| `type`   | `rect`, `ellipse`, `sticky`, `text`, `arrow`, `pen` or `frame`                              |
| `x`, `y` | Top-left corner in board pixels; `y` grows downward                                         |
| `w`, `h` | Size. For an `arrow`, the line runs from `x,y` to `x+w,y+h`, so `w` and `h` can be negative |
| `z`      | Stacking order; higher draws on top. Frames present lowest `z` first (section 5)            |
| `color`  | `ink`, `gray`, `red`, `orange`, `yellow`, `green`, `blue` or `violet`                       |
| `text`   | The shape's own label. On a `frame` it is the frame's name                                  |
| `frame`  | The id of the frame the shape sits in                                                       |
| `points` | `pen` only: a flat `[x0, y0, x1, y1, …]` list relative to `x,y`                             |
| `from`   | `arrow` only: the id of the shape the arrow starts on                                       |
| `to`     | `arrow` only: the id of the shape the arrow ends on                                         |

There is **no** field for the font, font size, text alignment, padding,
stroke style or roughness. Those come from the editor's defaults:

- Text is Inter at 20px, set by the board, not by you. A box's name and a
  one-line heading are bold; the words on a sticky are regular.
- Every label, on a `rect`, `ellipse` or `sticky`, is centred across and
  down its shape. A name with details under it (section 3) starts at the
  left edge instead, on a `rect` or a `sticky`.
- A label on a `rect` or `sticky` sits 16px inside its shape's edge.
- Lines are clean, not hand-drawn, corners are rounded and arrowheads are
  solid. An edge stays at least 1.5px wide on screen however far out someone
  zooms.

You send a color's name, and the board draws it one way on a light board and
another on a dark one, so a color means the same thing on both:

| Shape             | On a light board                            | On a dark board                                  |
| ----------------- | ------------------------------------------- | ------------------------------------------------ |
| `rect`, `ellipse` | A white card with an edge in the color      | A dark gray card with an edge in the color       |
| `sticky`          | A pale tint of the color, with a thin edge  | A dark gray card with a bright edge in the color |
| `frame`           | A quiet gray panel, whatever `color` it has | A quiet dark panel, whatever `color` it has      |
| `arrow`, `pen`    | The color                                   | A brighter version of the color                  |
| `text`            | The color, except orange and yellow: ink    | A light version of the color                     |

An `ink` or `gray` sticky is plain gray with no edge. Words in a box, an
ellipse or a sticky are ink whatever color the shape has, and gray in a `gray`
box or ellipse. Pictures, prints and previews of a board use the light colors.

Do not write prose or ids that pretend otherwise, and do not try to fake a
missing setting with extra shapes (a second text shape on top of a box to
"left-align" it, a white rectangle as padding). Draw the best board those
defaults allow, and say plainly what they did not allow.

## 2. Put the text in the shape

Give every box, ellipse and sticky its words through its own `text` field.
The editor turns that into a label bound to the shape, so the label moves,
resizes and is deleted with it, and `read_board` reports the text as that
shape's.

Never draw an empty `rect` and lay a separate `text` shape over it. That
overlay is a different object: it does not move when the box is dragged, it
does not wrap to the box, and `read_board` lists it as loose text beside an
empty box. Use a `text` shape only for words that belong to no shape: a
heading above a group, a note in the margin.

## 3. Size each shape for its words

The editor wraps a label to its shape's width, 16px in from each side, and
then **grows the shape's height** to fit. It never widens the shape, so a box
that is too narrow comes out tall and thin, and a word longer than the line
breaks in the middle ("Authen / tication" in a 100px box). Measured at the board's
20px:

- An average character is 10 to 12px wide ("Payment" is 85px in bold, "Order
  confirmed" 160px), and a wide one like W is 20px; budget **12px**.
- One line is **23px** tall.

So for a label, with the 32px of padding and a little room to spare:

```text
w ≥ 12 × (characters in the longest line you want) + 40
w ≥ 12 × (characters in the longest single word) + 40
h ≥ 23 × (number of lines) + 40
```

Keep box labels short: a name or a few words, two lines at most. When a box
needs more, write its name, a blank line, then the details: the name is drawn
bold and the details in smaller gray words under it, both from the left edge.
Count the blank line when you work out `h`:

```json
{
  "type": "rect",
  "x": 40,
  "y": 80,
  "w": 320,
  "h": 140,
  "text": "Job queue\n\nHolds each job until a worker is free"
}
```

Put a sentence on a `sticky`, which is meant for it, and give the sticky room: a
260×160 sticky holds one sentence of about 55 characters on three lines. An ellipse has much less room for text than
its box suggests; use a `rect` unless the shape means something.

When the board has been opened, `read_board` returns each shape's real size.
If a shape came back taller than you sent it, its words did not fit: widen
it, shorten the words, or both, and move what sits below it.

## 4. Lay it out on a grid

- Put every coordinate and size on a 20px grid.
- Shapes in a row share one `y` and one `h`; shapes in a column share one `x`
  and one `w`. Same kind, same size.
- Leave at least 80px between shapes that an arrow joins, and 40px between
  any two shapes, so arrows and labels never touch.
- Run the main flow one way, left to right or top to bottom, and keep it
  there.
- Group with a `frame` named for what is inside it ("Checkout", "Week 1"),
  with 40px between its edge and the shapes in it. Pass `frame` on each shape
  that belongs to it.
- Use color to mean something (one color for the risky step, gray for what is
  out of scope), not to decorate. Most of the board is `ink`. On a dark board
  a sticky's color is its edge alone, so say in a word what the color means
  the first time you use it.
- Read order is position: `read_board`'s outline lists a frame's shapes top
  to bottom, then left to right, so a board laid out in reading order also
  reads well as text.

## 5. Present shows frames in `z` order, not by name or position

The board's Present button shows one frame per screen, and next and
previous step through the frames in stacking order: lowest `z` first, and
by id where two frames have the same `z`. Nothing else sets that order. A
frame named "01 · Start here" is not first because of its name, a frame at
the top left is not first because of where it sits, and the order you list
shapes in a call means nothing, because the board receives them as a map.

So when a board has more than one frame:

- Give every frame its own `z`, rising in the order the frames should be
  presented, and lower than the `z` of every shape inside them, so the
  frames stay behind their content: for nine frames, `z` −90 for the
  first through −82 for the ninth, with the content at 0 and above.
- Number the frame names as well ("01 · Start here", "02 · Setup") when
  the order matters to a reader. The numbers help the reader but do not
  set the order.
- `read_board` lists `frames` in Present order, so check that list against
  the numbers after every change. It is a quick check, not the proof: the
  proof is stepping through Present (section 9).

The order can change after the board is first drawn:

- A frame you send again with any field changed is drawn again, on top of
  everything, so it moves to the end of Present.
- A frame a person draws is added on top, so it comes last.

To put the frames of a drawn board back in order, `read_board` first, then
send every frame in one `edit_board` call with its `x`, `y`, `w`, `h` and
name exactly as `read_board` shows them now, and new `z` values rising in
Present order and different from the ones they have. The frames are drawn
again together, in that order. Copy each frame's position and size from
`read_board`, not from what you first sent: a person may have moved one,
and anything else snaps it back. Then check Present again.

If Present is still out of order after that, set the frames' order keys
directly in the board's data store, which the Bisque API serves and the
`bisque api` command calls as you. Each drawn element is stored, with its
own `z`, in one of the documents `canvas/0` … `canvas/7`:

```text
GET   /v1/artifacts/<id>/state?prefix=canvas
PATCH /v1/artifacts/<id>/state/canvas/<n>
      { "expected_revision": <that document's revision>,
        "change": { "elements": { "<frame id>": { "z": <new key> } } } }
```

Change nothing but the frames' `z`, with one patch for each document that
holds a frame. Pick values that no other frame on the board has: a copy of
the board that someone has open renumbers two frames that share a `z`, and
it can do that between two of your patches. A patch refused because the
document changed means someone else wrote it first; read it again and
retry. Then read every document again, and repeat until the frames' `z`
values run in Present order.

## 6. Arrows

Give every arrow that joins two shapes their ids in `from` and `to`. The
editor then attaches it to them, the way a person's arrow is attached when
its end is dropped on a box: it follows when either shape is dragged, and
`read_board` reports what it connects. The ids can name any box, ellipse,
sticky or text on the board, a person's included; attaching to their shape
changes nothing else about it.

An arrow with both ends attached is drawn by the editor, not by you: it leaves
and enters by the sides that suit the two shapes, turns at right angles, goes
round the other shapes, spreads out from arrows that share a side, and leaves
a gap in the line for its label. When someone drags a shape, its arrows pick
new sides. `x`, `y`, `w` and `h` are still required, and they are where an end
goes that has no `from` or `to`, or whose shape is gone. So draw each arrow
from the middle of one shape's edge to the middle of the facing edge of the
next anyway:

```text
From A's right edge to B's left edge (B to the right of A):
  x = A.x + A.w          y = A.y + A.h / 2
  w = B.x − x            h = (B.y + B.h / 2) − y
```

Top to bottom works the same way, from the middle of A's bottom edge to the
middle of B's top edge. Line joined shapes up on a row or a column where you
can, and the arrows come out straight, with no turns.

Then:

- An arrow with only one of `from` or `to` is attached at that end alone.
  Its other end stays at the point you gave, and does not move when a shape
  does.
- `read_board` reports each end of an arrow on its own: `from` is the shape
  its start is attached to and `to` the shape its end is attached to, each
  `null` when that end is loose. Describe each end by its own field. Only
  when both are set does the whole arrow follow both shapes. An end you
  attached that comes back `null` was let go by a person; that is their
  edit, and it stays let go when the board is reopened.
- An arrow a person has bent keeps the path they gave it, until you re-send
  it changed (section 7).
- An arrow you drew with neither field stays where you put it when someone
  drags a box. When you move a shape, re-send those loose arrows that touch
  it in the same `edit_board` call. Attached arrows follow on their own.

## 7. Re-sending a shape replaces what a person did to it

The editor remembers what it drew from each of your shapes. When you send a
shape again:

- **Unchanged**, field for field: nothing happens. Re-sending it does not
  move it back, and does not undo anything a person did to it.
- **Changed** in any field: the editor draws it again from what you sent, the
  next time the board is opened. Whatever a person did to that shape is
  replaced: a move, a resize, a new label, a colour, and on an arrow, an end
  they let go of or attached elsewhere.
- **`null`**: removes the shape and its label.

Shapes a person drew are not yours, and `edit_board` never changes them.

So `read_board` before every `edit_board`, and change only what the task
needs. When a person has moved or retyped one of your shapes, send its
position, size and text as `read_board` shows them now, plus your change;
re-sending what you first sent snaps their change back. Leave an arrow alone
when one of its ends is `null` that you sent attached: re-sending it would
attach that end again.

## 8. A worked example

A three-step flow in a frame, with a note under it. Every size follows
section 3, every coordinate is on the grid, and each arrow is attached to the
two boxes it joins and runs edge to edge between them:

```json
{
  "flow": {
    "type": "frame",
    "x": 0,
    "y": 0,
    "w": 1060,
    "h": 420,
    "text": "Checkout"
  },
  "cart": {
    "type": "rect",
    "x": 40,
    "y": 80,
    "w": 220,
    "h": 80,
    "text": "Cart",
    "frame": "flow"
  },
  "pay": {
    "type": "rect",
    "x": 400,
    "y": 80,
    "w": 220,
    "h": 80,
    "text": "Payment",
    "frame": "flow"
  },
  "done": {
    "type": "rect",
    "x": 760,
    "y": 80,
    "w": 220,
    "h": 80,
    "text": "Order confirmed",
    "frame": "flow"
  },
  "cart-pay": {
    "type": "arrow",
    "x": 260,
    "y": 120,
    "w": 140,
    "h": 0,
    "from": "cart",
    "to": "pay",
    "frame": "flow"
  },
  "pay-done": {
    "type": "arrow",
    "x": 620,
    "y": 120,
    "w": 140,
    "h": 0,
    "from": "pay",
    "to": "done",
    "frame": "flow"
  },
  "decline": {
    "type": "sticky",
    "x": 400,
    "y": 220,
    "w": 260,
    "h": 160,
    "color": "yellow",
    "text": "A declined card retries once, then emails the customer.",
    "frame": "flow"
  }
}
```

Pass it as `board.shapes` on `create_artifact`, or as `shapes` on
`edit_board`. Ids are yours to choose; prefix them by area (`pay-`, `ops-`)
on a big board so you can find them again, and never reuse an id a person's
shape already has.

## 9. Look at it before you hand it over

A board you have only read back as data is not checked. The shapes you send
are drawn only when someone opens the board; until then `read_board` marks
them `pending`. So:

1. **Open the board's URL** in a browser you can drive and screenshot,
   signed in as the account that owns it, and wait until the shapes appear.
2. **Screenshot it at 100% zoom** and at fit-to-screen, and look:
   - Does any text run outside its shape, or break in the middle of a word?
     Widen that shape or shorten its words, and move what sits below it.
   - Do the rows and columns line up, with even gaps?
   - Does every arrow start and end on the shapes it joins, and is there room
     between the shapes for its turns and its label?
   - Is there loose text that should have been a shape's label?
   - Is it readable at 100%, not only when zoomed in?
   - Does it still read in the other theme, light or dark?
3. **Drag one box that has arrows** a short way. Drag a shape you drew,
   never a person's. Just before the drag, `read_board` and note that
   shape's `x` and `y` as they are now, which may differ from what you sent
   if someone moved it. Screenshot after the drag and check that each arrow
   you attached followed it, and say which loose arrows did not. Then undo the drag (Cmd+Z or Ctrl+Z), and check with `read_board`
   that the shape is back at the `x` and `y` you noted just before the drag.
   Undo can be lost when someone else edits the board at the same moment; if
   the shape did not come back, drag it back by hand, because re-sending an
   unchanged shape does not move it.
4. **Present it, when it has more than one frame.** Press Present and
   write down the label in the bar at the bottom, "1 / 9 · 01 · Start
   here". Press next until the last frame and previous until the first,
   and write down every label on the way. Check that frame 1 is the one
   meant to open the board, that each next goes to the following number,
   and that previous goes back through the same frames in reverse. A
   `read_board` whose `frames` list is in order does not replace this:
   until the board is first opened, that list shows the order you sent,
   not the order the board was drawn in. If the order is wrong, fix it as
   section 5 says and present it again. Exit when you are done.
5. **`read_board` again.** Fix what the screenshot and the real sizes show,
   and repeat until nothing is left that you can fix with the fields in
   section 1.

If the Impeccable design skill is installed, run its critique on the
screenshot as well: hierarchy, spacing, alignment and how the board reads at
a glance.

If you cannot open a browser, say so in your reply: the board was laid out by
these rules but not looked at, the arrows were not drag-tested, and the
Present order was not stepped through. Never call an unseen board checked.

## 10. When you hand it over

Say who can open it (the `artifacts` skill's rule), what is on it in a
sentence, the order Present showed the frames in when you stepped through
it, and anything the editor's defaults still get wrong that you could
not fix from here: an arrow you left loose that will not follow a dragged
box, or a label the board's fixed padding still crowds.

Shapes people drew are theirs. `read_board` shows them; `edit_board` cannot
change them, and you do not draw over them or rebuild them as your own.
