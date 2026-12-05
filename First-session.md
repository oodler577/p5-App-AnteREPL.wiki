# Your first session

Start `anterepl`. There is no `READY>` prompt. Type on the blank row below
the banner. The examples below show **input** separately from output.

## Run a line immediately

Type:

```perl
say "hello";
```

It prints `hello`. Quote strings as you would in a Perl script: `say hi` is
not a shortcut for `say "hi"`.

## Store a small program without typing numbers

Enter these four lines:

```text
AUTO
say "hi"
say "there!"
AUTO OFF
```

The two Perl statements are stored quietly, with numbers assigned internally.
They have not run yet. Use `AUTO ECHO ON` if you want numbered copies printed
after each entry. `AUTO OFF` returns you to immediate execution. Ctrl-C or Ctrl-D
while entering text also ends AUTO and keeps the completed stored lines.

Type `LIST`. The listing is:

```perl
5  say "hi";
10 say "there!";
```

The numbers are left-aligned, with spaces on their right so the code lines
start together. Missing statement semicolons were supplied when stored.

Type `RUN`. Output:

```text
hi
there!
```

## Change one line

Type:

```perl
10 say "again!"
```

This replaces line 10. `RUN` now prints `hi` followed by `again!`.

You can also type `LIST`, move up into its line 10 using the arrow keys,
change the text there, and press Enter. That submits the edited row to the
program. Moving or typing on the screen alone does not change stored source.

## Insert between existing lines

```perl
7 say "in between"
```

`RUN` executes lines 5, 7, and 10 in numeric order. The numbers are editing
addresses, not BASIC jump labels. Type `7` alone to delete that line; `UNDO`
restores it.

## Save and return later

```text
SAVE hello.bperl
QUIT
```

The REPL restores the terminal and prints:
`Thank you, i hope something good happens to you today!`

Next time:

```sh
anterepl hello.bperl
```

Loading does not run the program. Type `RUN` when ready.

Prefer a regular Perl file? Use `SAVE hello.pl`. It saves the current source
without editing numbers. To create a file with AnteREPL's default pragmas,
use `EXPORT hello.pl`; then `perl hello.pl` can run this example independently.

## Open the whole program in your editor

Type `EDIT`. Save and close the editor when done. Changed source is reloaded
into memory and numbered 10, 20, 30, ... . Type `RUN` to try it, and `SAVE` to
write it back to the program file. `UNDO` can reverse the complete editor edit.

Continue with [Editing and screen controls](Editing-and-screen) or
[Files and EDIT](Files-and-EDIT).
