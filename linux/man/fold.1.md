# FOLD(1)

## NAME

fold - break long lines

## SYNOPSIS

**fold**
\[**-bs**\]
\[**-w** *width*\]
\[*file* ...\]

## DESCRIPTION

**fold**
writes the lines of each
*file*,
or of the standard input without one or for
**-**,
and puts a newline in front of each character that would go past the
*width*
of a line, 80 columns by default.

A tab goes to the next column after a multiple of 8, a backspace goes back one
column, and a carriage return goes back to the first one; no newline is put
right in front of or behind a backspace or a carriage return.
In a UTF-8 locale a character is one column and is never broken; otherwise
each byte is a character of its own.
A character that is wider than the
*width*
gets a line of its own.

## OPTIONS

- **-b**\
  Count bytes, also for tabs, backspaces and carriage returns.
  In a UTF-8 locale a character counts with all its bytes and is not broken.

- **-s**\
  Break a line after the last blank in front of the character that does not
  fit, if there is one.

- **-w** *width*\
  Break the lines after this number of columns or bytes.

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
  All files were folded.

- **1**\
  An option or the
  *width*
  was wrong, a file could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the file, for example

```
2	errno	coreutils:open()	file
```

for a file that is not there.

## EXAMPLES

Break the lines of a text at blanks after 72 columns:

```
fold -s -w 72 notes.txt
```

Cut a long line of base64 into lines of 76 bytes:

```
fold -b -w 76 data.b64
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**fold**
follows POSIX.1-2024 (Issue 8).
A
*width*
below the columns of a character, which the standard leaves undefined, gives
that character a line of its own.
Besides the POSIX locale it knows UTF-8 locales, where each character is one
column, also the ones that are wider on a terminal.

### GNU Coreutils

Compared with GNU
**fold**
9\.7:

- In the POSIX locale the output is the same.

- GNU
  **fold**
  counts bytes also in a UTF-8 locale, and so breaks characters.

- GNU
  **fold**
  puts a newline right behind a carriage return, which POSIX does not allow,
  and in front of a tab that is wider than the
  *width*
  after a backspace.

- GNU
  **fold**
  also takes the old form
  <b>-</b>*width*
  and has the long forms like
  **--spaces**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *fold: file: No such file or directory*
  form of GNU.

## SEE ALSO

[**expand**(1)](expand.1.md),
[**fmt**(1)](fmt.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**fold**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/fold.html>
