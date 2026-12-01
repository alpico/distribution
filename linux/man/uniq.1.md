# UNIQ(1)

## NAME

uniq - write the lines of a file without repeated ones

## SYNOPSIS

**uniq**
\[**-c**|**-d**|**-u**\]
\[**-iz**\]
\[**-f** *fields*\]
\[**-s** *chars*\]
\[**-w** *chars*\]
\[*input*
\[*output*\]\]

## DESCRIPTION

**uniq**
reads the lines of the
*input*,
or of the standard input without one or for
**-**,
and writes each of them once when the same line follows it, to the
*output*
or to the standard output.
Only lines after each other count as the same, so the input is usually
sorted.
The newlines are not compared.

In a UTF-8 locale a character of
**-s**
and
**-w**
is the bytes of UTF-8; otherwise each byte is a character of its own.

## OPTIONS

- **-c**\
  Write the number of the lines in front of each line, and a space.

- **-d**\
  Write only the lines that are repeated.

- **-u**\
  Write only the lines that are not repeated.

- **-f** *fields*\
  Do not compare the first
  *fields*
  fields of the lines: blanks and the characters up to the next blank.

- **-s** *chars*\
  Do not compare the first
  *chars*
  characters, after the fields of
  **-f**.

- **-w** *chars*\
  Compare no more than
  *chars*
  characters.

- **-i**\
  Compare letters without their case.

- **-z**\
  Lines end with a NUL byte instead of a newline.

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
  The lines were written.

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
what was wrong, and more about it, for example

```
0	errno	coreutils:fields	invalid number	x
```

## EXAMPLES

Count how often each word comes up:

```
tr -s ' ' '\n' < text | sort | uniq -c
```

Write the lines that more than one file has:

```
sort a.txt b.txt | uniq -d
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**uniq**
follows POSIX.1-2024 (Issue 8).
The count of
**-c**
is written as
*%d %s*,
as the standard asks.
**-i**,
**-w**
and
**-z**
are extensions, and
**+**
does not start options.
Besides the POSIX locale it knows UTF-8 locales.

### GNU Coreutils

Compared with GNU
**uniq**
9\.7:

- The lines that are written and the exit status are the same.

- GNU
  **uniq**
  writes the count of
  **-c**
  right aligned in 7 columns.

- GNU
  **uniq**
  counts bytes for
  **-s**
  and
  **-w**
  also in a UTF-8 locale, takes the old forms
  <b>-</b>*fields*
  and
  <b>+</b>*chars*, and also has
  **-D**
  and
  **--group**
  for all repeated lines, the long forms like
  **--count**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *uniq: x: invalid number of fields to skip*
  form of GNU.

## SEE ALSO

[**comm**(1)](comm.1.md),
[**sort**(1)](sort.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**uniq**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/uniq.html>
