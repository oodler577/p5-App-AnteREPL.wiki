# AnteREPL: a working screen for Perl

**App::AnteREPL** installs **`anterepl`**. It combines real Perl with the useful
parts of a BASIC prompt: type a statement to run it, store a program by line
number, list it, edit it, and run it again. The author finds AnteREPL useful
for short scripts, learning Perl and exploratory troubleshooting. In 0.05 the
banner displays the distribution version and abbreviated build Git SHA,
and the right side of the top border shows the screen occupancy percentage.

Start with [Installation](Installation), then follow the
[first-session walkthrough](First-session). You do not need to know C64 BASIC.

## Three things to keep separate

| Thing | What it contains | How you work with it |
|---|---|---|
| Visible screen, or “VRAM” | The area inside the white border; no hidden history | Move to a row, change it, press Enter to submit it |
| In-memory program | Perl source indexed by editing numbers | `AUTO`, numbered input, `LIST`, `EDIT`, `LOAD`, `RUN`, `SAVE` |
| Live Perl state | Variables and functions from executed code, plus process `%ENV` | Immediate Perl, `DUMP`, `PEEK`, and `ENV` commands |

`SAVE` writes program source, not the screen or live variables. `EDIT` opens
the **program** in your local editor; `EDIT ENV` opens the **environment**.
Changing a screen row has no effect until you press Enter on it.

A single-line command legend stays below VRAM. Type a label and press Enter; `H`
shows every command. An 80x24 terminal has a 78x21 working area. Insert mode
requests a blinking bar cursor; overwrite requests a blinking block. Plain
mode uses normal terminal input without the frame, legend, or cursor styling.

Think of the screen as graph paper. Shrinking cuts off cells and saves one
separate copy; growing adds empty cells. `RECOVER` restores that copy only
when you ask and the terminal is large enough. Your numbered program stays
in its own notebook. See [screen resizing, explained simply](Editing-and-screen).

## Choose a task

- [Write and run your first program](First-session)
- [Play the bundled demo games](Games)
- [Use AUTO, edit LIST output, and navigate the screen](Editing-and-screen)
- [Load a .pl, use your editor, and save your work](Files-and-EDIT)
- [Inspect, edit, and reload environment variables](Environment-and-shell)
- [Work with persistent values, multiline structures, dump, and peek](Perl-workspace)
- [Look up a command, alias, or keyboard control](Command-reference)
- [Review command shortcuts and immediate definition shorthand](Shortcuts-and-shorthand)
- [Work through the human QA/QC session](Human-QAQC)
- [Resolve common surprises](Troubleshooting)

The complete offline reference is available with `HELP`, `anterepl --help`,
and `perldoc App::AnteREPL`. This wiki adds walkthroughs and worked examples.

[Source and releases](https://github.com/oodler577/p5-App-AnteREPL) ·
[Report an issue](https://github.com/oodler577/p5-App-AnteREPL/issues)
