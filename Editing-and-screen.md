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

Typing overwrites by default, like the C64 screen editor. Press Insert if you
want inserted characters to move later text right. LIST's alignment padding
does not become extra source indentation when you resubmit a listed row.

You can edit other output too. Enter submits its text using the same command
rules as fresh input. Be deliberate about which row you submit.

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
is unfinished, Ctrl-C cancels it and ends AUTO.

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
| Enter | Submit selected row or its grouped multiline entry |
| Insert | Toggle overwrite/insert |
| Backspace / Delete | Remove characters |
| Tab | Insert spaces to the next four-column tab stop |
| Home / End | Start/end of current row |
| PageUp / PageDown | Traverse retained screen rows |
| Esc / Ctrl-End | Move to a fresh blank row at the bottom |
| Ctrl-Home | Move to the oldest retained row |
| Ctrl-U | Clear current row |
| Ctrl-L | Redraw |
| Ctrl-C | Cancel entry/end AUTO, or interrupt running Perl |
| Ctrl-D | Exit if source is saved; otherwise report unsaved source |

The session retains up to 5,000 rows. Long rows scroll horizontally instead
of wrapping. Wide or combining Unicode characters can misalign the cursor.
The screen is not saved between sessions; use `SAVE` for program source.
