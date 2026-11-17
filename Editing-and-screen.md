# Editing and the scrolling screen

AnteREPL keeps a session screen of input and output. New output scrolls
upward. The cursor moves through the displayed text; up-arrow does not select
a command from shell history.

## Change source through LIST

1. Type `LIST`.
2. Move up to the row you want to change.
3. Edit the Perl after its line number.
4. Press Enter on that row.
5. Type `RUN` to try the updated program.

Typing inserts by default, including when you move up to edit an earlier row.
Press Insert to toggle overwrite mode. LIST's alignment padding
does not become extra source indentation when you resubmit a listed row.

You can edit other output too. Enter submits its text using the same command
rules as fresh input. Be deliberate about which row you submit.

## Rerun an earlier entry

Move up to an earlier command, edit it, and press Enter. Its result replaces
the previous output immediately below that entry. For example, change
`say triple(14)` to `say triple(3)` and the `42` underneath becomes `9`.
Repeated reruns do not accumulate result lines at the bottom.

Shorter results remove leftover old output; a silent rerun removes its old
result entirely. Later entries and their output remain intact, without an
added blank spacer. The cursor stays immediately below the new result, at
the start of the following entry if one exists. Esc or Ctrl-End takes you
to a fresh row at the bottom. Blank lines deliberately printed by Perl remain.

For multiline entries, output goes below the whole group, even when you
submit from the middle. Errors, LIST output, and program input prompts use
the same placement. This only replaces displayed results: executing Perl
again still repeats its side effects. Plain mode is unchanged.

## Clear the screen and keep "VRAM"

Type `CLS`. The display becomes blank and the cursor returns to the top left.
The in-memory program ("VRAM"), live Perl variables, `%ENV`, AUTO settings,
save filename, unsaved status, and source undo are all preserved.

```text
10 say "still here"
CLS
LIST
10 say "still here";
RUN
still here
```

CLS also removes retained screen rows, so PageUp cannot recover old output.
Use `LIST` to display your program again. `CLEAR`/`NEW` erase the program;
Ctrl-L redraws the existing display. In plain mode, CLS clears an ANSI-capable
terminal; it produces no output when redirected, piped, or using `TERM=dumb`.

## AUTO entry

| Command | Where new source goes |
|---|---|
| `AUTO` | Start at 5, or 5 beyond the highest existing number; step by 5 |
| `AUTO 100` | Start at 100; step by 5 |
| `AUTO 100 20` | Start at 100; step by 20 |
| `AUTO OFF` | Return to immediate execution |
| `AUTO ECHO ON` / `AUTO ECHO OFF` | Enable/disable numbered copies after storing; default OFF |

Occupied numbers are skipped. AUTO does not silently overwrite them. To
replace an existing line, submit an explicitly numbered entry. `STATUS`
shows the next automatic number and increment.

AUTO stores quietly by default: your input stays visible, but no second,
numbered copy is printed. `LIST` shows the assigned numbers. `AUTO ECHO ON`
enables those copies, and `AUTO ECHO OFF` disables them. This session preference
does not start or stop AUTO and survives leaving and re-entering AUTO.

Blank input does nothing. Commands such as `LIST`, `RUN`, `EDIT`, and `SAVE`
still work while AUTO is active. `EVAL say "now"` explicitly executes Perl
without storing it. `AUTO OFF` works as a new command; if a multiline entry
is unfinished, Ctrl-C or Ctrl-D cancels it and ends AUTO, retaining completed
stored lines. Ctrl-D leaves AnteREPL running while AUTO is active. In plain
terminal mode, use Ctrl-D on an empty physical input line.

Single-line statements get an implicit final semicolon. An entry spanning
several rows keeps its literal syntax and needs its own terminator:

```text
AUTO
$config = {
    retries => 3,
    names => [qw(Alice Bob)],
};
AUTO OFF
```

The completed block is stored as four numbered physical lines and is one
UNDO operation. Bracketed multiline paste also waits for Enter and stores
the complete pasted entry together.

For exact single-line input, use `10: source` or, during AUTO, `: source`.
This bypasses both semicolon insertion and continuation. It is useful for
heredoc content, POD, and other source whose punctuation must remain exact.

## List a useful portion

```text
LIST
LIST 10
LIST 10-50
LIST 10-
LIST -50
LIST10-50
LIST SLOW
LIST 10-500 PAUSE
```

Ranges include both endpoints. Spaces around the hyphen are accepted.
Long listings scroll row by row. `SLOW` starts at about four lines per second;
normal controlled output is about 33. `PAUSE` stops after each screenful.

While a controlled listing is running:

| Key | Action |
|---|---|
| Space | Pause or resume |
| S | Switch slow/normal speed |
| Enter | Advance one row, then stay paused |
| Q, Esc, Ctrl-C | Stop listing |
| Other typing or cursor movement | Stop LIST and pass the key to screen editing |

In plain mode or a pipe, LIST prints the entire requested range without delays
or key reads. Short normal listings complete immediately.

## Screen keys

| Key | Action |
|---|---|
| Arrows | Move through screen text |
| Left at row start | Move to the end of the previous row; stop at the oldest retained row |
| Enter | Submit selected row or its grouped multiline entry |
| Shift+Enter / Ctrl-N | Insert newline at cursor without submitting; Shift+Enter requires a distinct key sequence |
| Insert | Toggle insert/overwrite; insertion is the default |
| Backspace / Delete | Remove characters |
| Tab | Insert spaces to the next four-column tab stop |
| Home / End | Start/end of current row |
| PageUp / PageDown | Traverse retained screen rows |
| Esc / Ctrl-End | Move to a fresh blank row at the bottom |
| Ctrl-Home | Move to the oldest retained row |
| Ctrl-U | Clear current row |
| Ctrl-L | Redraw |
| Ctrl-C | Cancel entry/end AUTO, or interrupt running Perl |
| Ctrl-D | End AUTO/cancel unfinished input; outside AUTO, exit only if source is saved |

The session retains up to 5,000 rows. Long rows scroll horizontally instead
of wrapping. Left crosses row boundaries one at a time, including empty rows,
and scrolls the view when needed. Wide or combining Unicode characters can
misalign the cursor.
The screen is not saved between sessions; use `SAVE` for program source.

## Insert a line while editing a block

Move to the insertion point and press Shift+Enter or Ctrl-N. The row splits at
the cursor, and both halves remain part of the same multiline entry. At the
start or end of a row, this makes room for another line. It works even when
the block is already complete, without running it. Enter still submits the
whole group once its braces are closed, including from a row in the middle.
Insert/overwrite mode continues to control subsequent typing.

Some terminals send ordinary Enter for Shift+Enter, making them impossible
for the app to distinguish. Use Ctrl-N, or configure Shift+Enter to send
`ESC [ 13 ; 2 u` (CSI-u) or `ESC [ 27 ; 2 ; 13 ~` (xterm), without the spaces.
AnteREPL recognizes these sequences but does not enable a terminal-wide keyboard
protocol. These editing keys apply to screen mode, not `--plain` or a running
program's STDIN input.
