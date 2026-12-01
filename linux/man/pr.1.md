# PR(1)

## NAME

pr - paginate files for printing

## SYNOPSIS

**pr**
\[<b>+</b>*first*<b>\[</b>:*last*\]\]
\[<b>-</b>*column*<b>\]</b>
\[**-adFfJmprtT**\]
\[**-e**\[*char*\]\[*gap*\]\]
\[**-i**\[*char*\]\[*gap*\]\]
\[**-n**\[*char*\]\[*width*\]\]
\[**-s**\[*char*\]\]
\[**-S**\[*string*\]\]
\[**-h** *header*\]
\[**-l** *lines*\]
\[**-o** *offset*\]
\[**-w** *width*\]
\[**-W** *width*\]
\[**-D** *format*\]
\[**-N** *number*\]
\[*file* ...\]

## DESCRIPTION

**pr**
writes the
*file*s,
or the standard input without one or for
**-**,
in pages of 66 lines.
A page starts with a header of five lines: two empty ones, a line with the
time of the last change of the file, its name and the number of the page, and
two empty ones.
It ends with a trailer of five empty lines.
Pages of at most ten lines have neither.
A form feed in the input ends a page.

The time is local, as
**date**
writes it with
**+%b %e %H:%M %Y**,
like
**Mar  5 06:07 2024**,
and the current one for the standard input.

With columns, the lines go down the first column, then the next one, and the
columns of the last page are balanced.
They divide the width of 72 apart by a space, the lines are cut to the width
of their column, and their tabs become spaces, and the blanks of the output
become tabs where they can.

## OPTIONS

- <b>+</b>*first*\[<b>:</b>*last*\]\
  Write only the pages from
  *first*
  to
  *last*.

- <b>-</b>*column*\
  Write the lines in
  *column*
  columns.

- **-a**\
  Write the lines across the columns instead of down.

- **-m**\
  Write every file in a column of its own, side by side.

- **-d**\
  Write an empty line behind every line.

- **-e**\[\
  *char*\]\[*gap*\]
  Expand the tabs of the input, or the character
  *char*,
  to the columns of every
  *gap*,
  or of every 8 without one or for 0, counted from the start of the text.
  A tab apart from
  *char*
  keeps the columns of every 8.

- **-i**\[\
  *char*\]\[*gap*\]
  Write the blanks of the output as tabs, or as the character
  *char*,
  where they reach the columns of every
  *gap*,
  or every 8.

- **-F**, **-f**\
  End a page with a form feed instead of the trailer and the empty lines.

- **-h** *header*\
  Write the
  *header*
  instead of the name of the file.

- **-D** *format*\
  Write the time with the
  *format*,
  which takes
  **%Y**,
  **%y**,
  **%m**,
  **%b**,
  **%d**,
  **%e**,
  **%H**,
  **%M**,
  **%S**
  and
  **%%**
  like
  [**date**(1)](date.1.md).

- **-l** *lines*\
  A page has
  *lines*
  lines.

- **-n**\[\
  *char*\]\[*width*\]
  Number the lines with
  *width*
  digits, 5 without them, and a tab or the character
  *char*
  behind them.

- **-N** *number*\
  Start the numbers at
  *number*.

- **-o** *offset*\
  Put
  *offset*
  spaces in front of every line.

- **-p**\
  When the output is a terminal, ring its bell and wait for a newline from
  */dev/tty*
  before every page.

- **-r**\
  Do not report files that cannot be opened.

- **-s**\[\
  *char*\]
  Join the columns of a line apart by a tab, or by the character
  *char*,
  instead of cutting them to a width.

- **-S**\[\
  *string*\]
  Put the columns apart by the
  *string*.

- **-J**\
  Join the whole lines of the columns.

- **-t**\
  Write neither header nor trailer.

- **-T**\
  Like
  **-t**,
  and drop the form feeds of the input as well.

- **-w** *width*\
  The columns divide the
  *width*.

- **-W** *width*\
  Like
  **-w**,
  and cut the lines of a single column to the
  *width*
  as well.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **TZ**\
  The time zone of the time in the header, which is sent to the service of time
  zones
  **tzd**(1).
  Without it, the zone is the one of the service.

## EXIT STATUS

- **0**\
  All files were written.

- **1**\
  An option was wrong, a file could not be read, or the output could not be
  written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name or the value, for example

```
0	errno	coreutils:invalid number	x
```

## EXAMPLES

Print a program with numbered lines:

```
pr -n main.c | lp
```

Put a list into three columns without the header:

```
ls | pr -3 -t
```

Compare two files side by side:

```
pr -m -t old.txt new.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**pr**
follows POSIX.1-2024 (Issue 8).
**-D**,
**-J**,
**-N**,
**-S**,
**-T**
and
**-W**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**pr**
9\.7:

- The output and the exit status are the same, apart from the header.

- GNU
  **pr**
  writes the time as
  **2024-03-05 06:07**,
  and takes a gap of 0 for
  **-e**
  and
  **-i**
  as an error.

- With
  **-m**
  and
  **-e**
  or
  **-i**,
  GNU
  **pr**
  writes some tabs and blanks differently.

- GNU
  **pr**
  has no
  **-p**,
  but also has
  **-c**
  and
  **-v**
  for control characters, the long forms like
  **--columns**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *pr: '-l PAGE_LENGTH' invalid number of lines: 'x'*
  form of GNU.

## SEE ALSO

[**fold**(1)](fold.1.md),
**lp**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**pr**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pr.html>
