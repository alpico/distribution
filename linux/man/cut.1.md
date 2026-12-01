# CUT(1)

## NAME

cut - write parts of each line

## SYNOPSIS

**cut**
**-b**
*list*
\[**-nz**\]
\[**--complement**\]
\[<b>--output-delimiter=</b>*string*\]
\[*file* ...\]

**cut**
**-c**
*list*
\[**-z**\]
\[**--complement**\]
\[<b>--output-delimiter=</b>*string*\]
\[*file* ...\]

**cut**
**-f**
*list*
\[**-d** *delim*\]
\[**-sz**\]
\[**--complement**\]
\[<b>--output-delimiter=</b>*string*\]
\[*file* ...\]

## DESCRIPTION

**cut**
writes the parts of each line of each
*file*,
or of the standard input without one or for
**-**,
that the
*list*
selects: bytes with
**-b**,
characters with
**-c**
or fields with
**-f**.

A
*list*
has numbers counted from 1 and ranges like
**2-5**
from one to the other,
**-4**
from the first and
**7-**
to the last, apart by commas or blanks.
The parts are written in the order of the line, each once, whatever the
order of the
*list*.
Parts that a line does not have are no error.

The fields are apart by tabs, or by the character of
**-d**.
A line without that character is written as it is, unless
**-s**.
The fields that are written are apart by the same character.

In a UTF-8 locale a character is the bytes of UTF-8; otherwise each byte is a
character of its own.

## OPTIONS

- **-b** *list*\
  Write the bytes of the
  *list*.

- **-c** *list*\
  Write the characters of the
  *list*.

- **-f** *list*\
  Write the fields of the
  *list*.

- **-d** *delim*\
  Fields are apart by the character
  *delim*;
  an empty one is a NUL byte.

- **-n**\
  With
  **-b**,
  do not split a character: a range starts at the first byte of its character,
  and a character that its end would split is left out.

- **-s**\
  With
  **-f**,
  leave out the lines without the delimiter.

- **-z**\
  Lines end with a NUL byte instead of a newline.

- **--complement**\
  Write the parts that the
  *list*
  does not select.

- <b>--output-delimiter=</b>*string*\
  Put the
  *string*
  between the parts that are written, also between ranges of bytes or
  characters; an empty one is a NUL byte.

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
  All files were read and written.

- **1**\
  An option or the
  *list*
  was wrong, a file could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option or a missing
*list*
gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and more about it, for example

```
0	errno	coreutils:positions are numbered from 1	0
```

## EXAMPLES

Write the names of the users:

```
cut -d : -f 1 /etc/passwd
```

Write the first 8 characters of each line:

```
cut -c -8 notes.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**cut**
follows POSIX.1-2024 (Issue 8).
Besides the POSIX locale it knows UTF-8 locales, where a character is the
bytes of UTF-8.
**-z**,
**--complement**,
**--output-delimiter**
and an empty
*delim*
are extensions.

### GNU Coreutils

Compared with GNU
**cut**
9\.7:

- In the POSIX locale the output and the exit status are the same.

- GNU
  **cut**
  counts bytes for
  **-c**
  also in a UTF-8 locale, and ignores
  **-n**.

- GNU
  **cut**
  also has the long forms like
  **--fields**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *cut: byte/character positions are numbered from 1*
  form of GNU.

## SEE ALSO

[**paste**(1)](paste.1.md),
**awk**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**cut**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cut.html>
