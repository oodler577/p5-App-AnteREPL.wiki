### Play and edit the bundled games

```text
LOAD breakout.bperl
RUN
```

Use the arrow keys and Space. Ctrl-C is **RUN/STOP**. It returns to the
editor with the game state in the Perl workspace. Try `DUMP $ball`, then
`CONT` (or `RRRRR`) to resume. Esc ends the game. `RUN` starts it again
from the listing. Use `LIST`, `EDIT`, and `SAVE my-breakout.bperl` to
make your own version.

`LOAD rail-gunner.bperl` loads the terminal edition of Rail Gunner. At
the title press M to choose a mode and Enter to start. Space toggles
continuous fire. During play, try `DUMP $ship` after RUN/STOP.

The games use the visible VRAM. At an 80 × 24 terminal size, both
courts fit. On a smaller window the game freezes and shows the required
size. Enlarge the window and press Enter to resume. The game's logical
court and objects stay the same during a resize.

The games are installed with AnteREPL and load by name from any directory.
A same-named local file takes precedence. Use an explicit filename on your
first SAVE of a bundled listing.

The brick-breaker uses original code and shapes, inspired by Saif Ahmed
(SAIFTYNET)'s [PerlayStation Breakout](https://blogs.perl.org/users/saif/2023/01/my-family-and-other-fish.html).
Saif's Term::Graille 0.10 or newer is an optional canvas backend. Rail
Gunner is by Brett Estrade and Andrew Gillham and carries its original
[MIT license](https://github.com/p8ug/rail-gunner/blob/main/LICENSE).

### Writing a game

Call `App::AnteREPL::Game->start` from a numbered Perl listing with
`width`, `height`, a `tick` callback, a `draw` callback, and a short
`legend`. The tick receives an array reference of key presses and returns
true to keep playing. The draw callback receives a frame with
`tile($x, $y, $mask)` and `hud($text)`. Coordinates start at zero in the
upper-left corner. Each tile has four dots, with mask bits 1 and 2 on the
top row and 4 and 8 on the bottom row. The default lights all four.

Install Term::Graille to draw with the frame's `graille` canvas directly.
Use the canvas's drawing methods in `draw` and let the frame present it.
Keep callbacks short so the terminal can handle keys and RUN/STOP between
frames. State in package variables is available for inspection after a stop.
