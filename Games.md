# Bundled demo games

AnteREPL 0.03 includes two editable demos. Install the
[0.03 trial tarball](https://raw.githubusercontent.com/oodler577/p5-App-AnteREPL/0.03-draft/releases/App-AnteREPL-0.03-TRIAL.tar.gz)
to try them in an interactive terminal.

## Breakout

```text
LOAD breakout.bperl
RUN
```

Use Left and Right to move the paddle, Space to launch the ball, and P
to pause or resume. Try `DUMP $ball` after RUN/STOP.

## Rail Gunner

```text
LOAD rail-gunner.bperl
RUN
```

On the title screen, press M to cycle through Classic, Conway Life, HighLife,
Rule 30, and Rule 110. Press Enter to start. Use the arrows to move, Space to
toggle continuous fire, and P to pause or resume. Try `DUMP $ship` after
RUN/STOP.

## Stop, edit, and resume

Ctrl-C is **RUN/STOP**. It returns you to the editor with the current state
available to Perl. `CONT` or `RRRRR` resumes. Esc ends the game. `RUN`
starts a new game from the listing. Use `LIST` or `EDIT` to explore
the numbered Perl source, then `SAVE my-breakout.bperl` to save your own
copy. A same-named file in your current directory takes precedence.

Both games fit an 80×24 terminal. If the window gets too small, play
pauses and AnteREPL shows the required dimensions. Enlarge the window
and press Enter to resume.

## Performance

The games target 20 ticks per second. AnteREPL updates only the changed
parts of each row during play. If drawing falls behind, the loop can run
up to two ticks and draw once. This keeps simulation and keyboard
polling moving while limiting the number of frames sent.

In scripted opening play at 80×24 on the Linux development VM with
Term::Graille 0.10, the 0.03 trial optimization reduced average terminal
output per tick as follows.

| Game | Full-screen updates | Changed cells |
| --- | ---: | ---: |
| Breakout | 2,750 bytes | 14 bytes |
| Rail Gunner Classic | 4,298 bytes | 216 bytes |

Both demos held 20 ticks per second at 80×24 and 160×50 with terminal reads
limited to 24 KiB/s during play. These are measurements from scripted
openings. Output varies with gameplay, terminal size, and graphics backend.

## Credits

The original AnteREPL brick-breaker takes inspiration from
[PerlayStation Breakout](https://blogs.perl.org/users/saif/2023/01/my-family-and-other-fish.html)
by Saif Ahmed (SAIFTYNET), whose Term::Graille module is an optional canvas
backend. Rail Gunner is by Brett Estrade and Andrew Gillham. Its original
MIT notice is in the listing, also available with the
[Rail Gunner v1.5.0 release](https://github.com/p8ug/rail-gunner/releases/tag/v1.5.0).

## Writing a game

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
