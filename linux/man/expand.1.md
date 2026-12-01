# EXPAND(1)

## NAME

expand - turn tabs into spaces

## SYNOPSIS

**expand**
\[**-i**\]
\[**-t** *tablist*\]
\[*file* ...\]

## DESCRIPTION

**expand**
writes each
*file*,
or the standard input without one or for
**-**,
with each tab replaced by the spaces up to the next tab stop.
The tab stops are 8 columns apart by default.

A backspace goes back one column, and a newline, a vertical tab, a form feed
or a carriage return goes back to the first one.
In a UTF-8 locale a character is one column; otherwise each byte is a
character of its own.

## OPTIONS

- **-t** *tablist*\
  A single positive number puts the tab stops that many columns apart.
  A list of growing positive numbers, apart by commas or blanks, puts them at
  these columns, where a tab stop at
  *n*
  makes the next character the one in column
  *n*+1;
  a tab behind the last one becomes a single space.

- **-i**\
  Only expand the tabs in front of the first character of a line that is no
  space or tab.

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
the place of the failed call or what was wrong, and the name, for example

```
0	errno	expand:invalid tablist	4,2
```

## EXAMPLES

Show a file with tab stops every 4 columns:

```
expand -t 4 main.c
```

Line up the columns of a table at fixed places:

```
expand -t 10,30,40 table.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**expand**
follows POSIX.1-2024 (Issue 8).
The standard does not say how a carriage return, a vertical tab or a form feed
count; here they go back to the first column.
**-i**
is an extension.
Besides the POSIX locale it knows UTF-8 locales, where each character is one
column, also the ones that are wider on a terminal.

### GNU Coreutils

Compared with GNU
**expand**
9\.7:

- In the POSIX locale the output is the same, but for the characters of the
  next point.

- GNU
  **expand**
  counts a carriage return, a vertical tab and a form feed as a column, and
  bytes also in a UTF-8 locale.

- GNU
  **expand**
  puts the stops of several
  **-t**
  together, takes an empty
  *tablist*
  for the default, and has the forms
  <b>/</b>*n*
  and
  <b>+</b>*n*
  for the stops behind a list, the old form
  <b>-</b>*tablist*
  and the long forms like
  **--tabs**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *expand: tab sizes must be ascending*
  form of GNU.

## SEE ALSO

[**fold**(1)](fold.1.md),
[**unexpand**(1)](unexpand.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**expand**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/expand.html>
