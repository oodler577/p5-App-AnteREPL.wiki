# Command reference

Commands are case-insensitive except **EVAL**, which must be uppercase.
Lowercase `eval` is Perl's keyword. Quote filenames and arguments containing
spaces. Type `HELP` in AnteREPL for the complete offline reference, including
screen keys, startup switches, defaults, and literal-input rules.

## Program entry and inspection

| Input | Result |
|---|---|
| Ordinary Perl | Execute immediately, except during AUTO |
| `10 code` | Insert/replace line 10; supply a missing statement semicolon |
| `10: exact source` | Store one literal physical line |
| `10` | Delete line 10 |
| `AUTO [start [step]]` | Automatic numbering; default step 5, default start after highest number |
| `AUTO OFF` | End AUTO; Ctrl-C or Ctrl-D during entry also ends it |
| `AUTO ECHO ON` / `AUTO ECHO OFF` | Echo assigned numbered entries; OFF by default, independent of AUTO mode |
| `: exact source` | Literal one-line entry during AUTO |
| `RUN` | Evaluate the whole program in numeric order |
| `EVAL code` | Execute Perl explicitly, including during AUTO |
| `EVAL do { ... }` | Execute multiline blocks together without storing them |
| `STORE [start [step]]` | Copy pending uppercase EVAL source into the program without running it again; append by 5 by default |
| `? expression` | Evaluate in scalar context and display the result |
| `DUMP expression` | Display with Data::Dumper, e.g. `dump \%ENV` |
| `PEEK expression` | Inspect with Devel::Peek, e.g. `peek $FOO, 10` |

Editing numbers range from 1 to 999999999. AUTO skips existing numbers;
explicit numbered entries can replace them. Blank input does nothing.

STORE skips occupied numbers, uses one UNDO step, and leaves AUTO unchanged.
Single-line source gets a missing semicolon; multiline source stays literal.
Successful STORE consumes the pending entry. A new EVAL replaces it; a failed
EVAL or RESET clears it. Ordinary Perl calls leave it available. See
[trying and keeping functions](Perl-workspace#try-a-function-and-keep-it).

## Listing and editing

| Command | Result |
|---|---|
| `LIST` | All stored source, with aligned number column |
| `LIST 10` | One line |
| `LIST 10-50` | Inclusive range |
| `LIST 10-` / `LIST -50` | Open-ended range |
| `LIST10-50` | Compact range spelling |
| `LIST [range] SLOW` | Start slow |
| `LIST [range] PAUSE` | Pause after each screenful |
| `EDIT` | Edit program source in `$EDITOR` / `$VISUAL` / platform fallback |
| `DEL range` / `DELETE range` | Delete a line or range |
| `RENUM [start [step]]` | Renumber, default start 10 and step 10 |
| `REORDER [start [step]]` | Alias for RENUM |
| `UNDO` | Reverse a source edit; up to 50 retained |
| `CLS` | Clear display and retained screen rows; keep program ("VRAM"), variables, environment, and AUTO |
| `NEW` / `CLEAR` | Clear source and its save filename; keep workspace |
| `RESET` | Fresh workspace; keep source and process environment |
| `STATUS` | Line count, save state, filename, active AUTO next/step, and pending EVAL source |

LIST controls: Space pauses/resumes, S changes speed, Enter steps, and
Q/Esc/Ctrl-C stops. Other typing/movement ends LIST and goes to the screen
editor. Plain/batch output never pauses. See [screen keys](Editing-and-screen).

## Files

| Command | Result |
|---|---|
| `LOAD file` | Read native numbered source or ordinary Perl; no execution |
| `IMPORT file` | Read ordinary Perl as an unsaved copy without adopting filename |
| `SAVE [file]` | Write source; reuse remembered filename and format if omitted |
| `SAVE file.pl` | Select plain source format |
| `SAVE file.bperl` | Select numbered format |
| `EXPORT file` | Plain source plus default-pragmas prelude |

Other SAVE extensions retain the current format. Plain LOAD uses numbers
10,20,... . Changed EDIT source uses the same numbering; unchanged EDIT keeps
the previous numbers.

`LOAD`, `IMPORT`, `NEW`, `CLEAR`, `QUIT`, and `EXIT` guard unsaved source.
Only these accept a force suffix: `LOAD!`, `IMPORT!`, `NEW!`, `CLEAR!`,
`QUIT!`, and `EXIT!`. SAVE and EXPORT replace the named destination.

## Environment

| Command | Result |
|---|---|
| `ENV [name]` | All environment entries or one variable |
| `ENV SET name value` | Set literal value; quote spaces or an empty string |
| `ENV UNSET name` | Remove variable |
| `EDIT ENV` / `ENV EDIT` | Edit live environment as VAR=value lines |
| `ENV SAVE file` | Write environment snapshot |
| `ENV LOAD file` | Replace whole environment from file |
| `ENV RELOAD [file]` | Re-read last ENV SAVE/LOAD file, or specified file |
| `ENV RESET` | Restore startup environment |

There is no environment UNDO. Invalid files/editor results leave `%ENV`
unchanged. Values never undergo shell expansion. See
[Environment and shell](Environment-and-shell) for file syntax and examples.

## Shell, help, and exit

| Input | Result |
|---|---|
| `! command` | Run system shell; screen mode captures output with closed stdin |
| `!! command` | Lend the terminal to an interactive external command |
| `chdir '/path'` | Ordinary Perl: change this session's working directory |
| `HELP` | Complete built-in reference |
| `QUIT` / `EXIT` | Exit if source saved, or refuse with an explanation |
| `QUIT!` / `EXIT!` | Exit and discard unsaved source |
| Ctrl-D | End AUTO and cancel unfinished input; otherwise exit if source saved |

`! cd` changes only the child shell. Use `%ENV` or ENV SET for environment
changes that future child commands should inherit.

Startup flags are listed in [Installation](Installation). Screen navigation
and LIST pause keys are in [Editing and screen](Editing-and-screen).
