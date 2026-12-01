# UNEXPAND(1)

## NAME

unexpand - turn spaces into tabs

## SYNOPSIS

**unexpand**
\[**-a**|**-t**
*tablist*\]
\[*file* ...\]

## DESCRIPTION

**unexpand**
writes each
*file*,
or the standard input without one or for
**-**,
with the blanks at the start of each line turned into as many tabs as fit and
the spaces that are left.
The tab stops are 8 columns apart by default.

Spaces that end at a tab stop become a tab, and spaces in front of a tab
vanish in it.
A single space in front of a tab stop stays a space, unless more blanks follow.
A backspace goes back one column, and a newline to the first one.
In a UTF-8 locale a character is one column; otherwise each byte is a
character of its own.
The files are one text, so a line can go on in the next file.

## OPTIONS

- **-a**\
  Also turn the blanks in the rest of each line into tabs, where two or more of
  them end at a tab stop.

- **-t** *tablist*\
  A single positive number puts the tab stops that many columns apart.
  A list of up to 32 growing positive numbers, apart by commas or spaces, puts
  them at these columns, where a tab stop at
  *n*
  makes the next character the one in column
  *n*+1;
  behind the last one nothing is turned into tabs.
  **-t**
  works on the whole line, like
  **-a**.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **LC_ALL**, **LC_CTYPE**, **LANG**\
  The first one of them that is set and not empty is a UTF-8 locale if it has
  **UTF-8**
  or
  **utf8**
  in it, in any case.

## EXIT STATUS

- **0**\
  All files were written.

- **1**\
  An option or the
  *tablist*
  was wrong, a file could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call or what was wrong, and more about it, for
example

```
0	errno	unexpand:tabs	invalid list
```

## EXAMPLES

Indent a file with tabs instead of spaces:

```
unexpand file.c > tabbed.c
```

Pack the spaces of a table with tab stops every 4 columns:

```
unexpand -t 4 table.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**unexpand**
follows POSIX.1-2024 (Issue 8).
A single space in front of a tab stop is not turned into a tab, which the
standard leaves open.
Besides the POSIX locale it knows UTF-8 locales, where each character is one
column, also the ones that are wider on a terminal.

### GNU Coreutils

Compared with GNU
**unexpand**
9\.7:

- In the POSIX locale the output is the same.

- GNU
  **unexpand**
  counts bytes also in a UTF-8 locale.

- GNU
  **unexpand**
  also has
  **--first-only**
  to stop
  **-t**
  from working on the whole line, puts the stops of several
  **-t**
  together, has the forms
  <b>/</b>*n*
  and
  <b>+</b>*n*
  for the stops behind a list, the long forms like
  **--tabs**,
  **--help**
  and
  **--version**,
  and takes more than 32 tab stops.

- The diagnostics have the form described above instead of the
  *unexpand: tab sizes must be ascending*
  form of GNU.

## SEE ALSO

[**expand**(1)](expand.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**unexpand**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/unexpand.html>
