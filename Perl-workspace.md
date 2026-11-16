# The Perl workspace

Immediate input and `RUN` evaluate real Perl in a shared package. Line
numbers organize source; they do not turn Perl into BASIC or create GOTO
targets.

## Keep values between commands

```perl
$count = 3;
say $count;
```

The second line prints `3`. Package scalars, arrays, hashes, and subroutines
survive between evaluations. `our $count = 3` also works.

By contrast, `my $count = 3` belongs to that one evaluation. A separate input
line is a separate evaluation and cannot see the lexical. All source in one
`RUN` is evaluated together, so `my` variables work normally across its lines:

```perl
10 my $total = 6 * 7
20 say $total
RUN
```

This prints `42`. `say` is enabled by default. Strict subs and refs are on;
strict vars is off so workspace variables can be used without declarations.
Pragmas and lexical imports are local to the evaluation in which they occur.

## Define a multiline structure

Enter:

```perl
$FOO = {
    bar => 1,
    names => [qw(Alice Bob)],
};
```

Open delimiters continue onto another row. Closing the structure and pressing
Enter evaluates the complete entry. The screen retains the rows as a group;
editing a row in that group and submitting it evaluates the whole group again.

Continuation is a delimiter check, not a full Perl parser. For heredocs, POD,
or syntax it cannot recognize reliably, use `EDIT` or exact numbered source.
In AUTO, completed multiline entries are stored instead of executed and retain
their own semicolons. See [AUTO entry](Editing-and-screen).

## Inspect values and their internals

```perl
dump $FOO
dump \%ENV
? $FOO->{names}[0]
peek $FOO
peek $FOO, 10
```

`dump` calls `Data::Dumper::Dumper`. References let it display whole arrays
and hashes. `? expression` evaluates in scalar context and uses a terse Dumper
display. Ordinary expression input does not print its return value.

`peek` calls the core module **Devel::Peek**, showing scalar types, flags,
reference counts, and referenced values. The optional number limits traversal.
It operates directly on the expression, rather than a copied result.

DUMP and PEEK are AnteREPL commands, not added keywords inside stored programs.
In stored source, call the module functions explicitly:

```perl
10 use Data::Dumper ()
20 print Data::Dumper::Dumper($FOO)
```

## Input that resembles a command

AnteREPL recognizes commands and leading editing numbers first. Use an escape
when you specifically want Perl:

```perl
? 10 + 20
EVAL 10 + 20
EVAL say "RUN is just text here";
```

`?` displays the result; EVAL does not automatically display it. During AUTO,
EVAL is also how you execute a line immediately without storing it.

## Reset the right thing

| Command | Source program | Package variables/functions | `%ENV` |
|---|---|---|---|
| `RUN` | Retained | Shared and possibly changed by source | Shared |
| `NEW` / `CLEAR` | Cleared after unsaved-source check | Retained | Retained |
| `RESET` | Retained | Switch to a fresh workspace | Retained |
| `ENV RESET` | Retained | Retained | Restore startup environment |
| `UNDO` | Restore previous source edit | No rollback | No rollback |

Source files do not save live values. Initialize needed values in the source
before expecting an exported script to run on its own. Exceptions and Ctrl-C
do not undo side effects already performed by Perl. Perl's `exit` exits the app.

For normal screen output, use `say`, `print`, and `warn`. Simple `<STDIN>` line
input also works. Direct `system`/`exec` calls and arbitrary native XS output
can bypass the screen model; use `!`, `!!`, and PEEK for those operations.
