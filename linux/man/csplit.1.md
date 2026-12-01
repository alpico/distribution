# CSPLIT(1)

## NAME

csplit - split a file at lines given by context

## SYNOPSIS

**csplit**
\[**-ksz**\]
\[**-f** *prefix*\]
\[**-n** *number*\]
\[**-b** *format*\]
\[**--suppress-matched**\]
*file*
*arg*
...

## DESCRIPTION

**csplit**
reads the
*file*,
or the standard input for
**-**,
writes it in pieces into the files
**xx00**,
**xx01**
and so on, and writes the size of each piece in bytes.
Each
*arg*
tells where the next piece ends, from the current line on:

- *line*\
  A line number: the piece ends before this line.

- <b>/</b>*bre*<b>/</b>\[*offset*\]\
  The piece ends before the next line that matches the basic regular expression
  *bre*,
  or that many lines after it with an
  *offset*
  like
  **+2**
  or
  **-1**.
  **\\/**
  is a slash in the
  *bre*.

- <b>%</b>*bre*<b>%</b>\[*offset*\]\
  The same, but the lines up to there are skipped and make no piece.
  **\\%**
  is a percent sign in the
  *bre*.

- <b>{</b>*num*<b>}</b>\
  Repeat the
  *arg*
  before it
  *num*
  times; for a line number every that many lines.
  **{\*}**
  repeats it as often as it matches.

The rest of the file after the last
*arg*
is the last piece.
A
*line*
or a match that is not there is an error, after which the pieces are removed,
unless
**-k**.

A
*bre*
is a basic regular expression of POSIX; a backslash in front of a character
that has no meaning with it stands for that character.

## OPTIONS

- **-f** *prefix*\
  Name the pieces
  *prefix*<b>00</b>
  and so on instead of
  **xx**.

- **-n** *number*\
  Number the pieces with this many digits instead of 2.

- **-b** *format*\
  Number the pieces with this format of
  [**printf**(1)](printf.1.md)
  for a number, like
  **%03d**.

- **-k**\
  Keep the pieces after an error.

- **-s**, **-q**\
  Do not write the sizes.

- **-z**\
  Leave out the pieces that are empty.

- **--suppress-matched**\
  Leave out the lines where a piece starts.

The long forms
**--prefix**,
**--digits**,
**--suffix-format**,
**--keep-files**,
**--quiet**,
**--silent**
and
**--elide-empty-files**
are taken as well.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The file was split.

- **1**\
  An option or an
  *arg*
  was wrong, a line or a match was not there, or a file could not be read or
  written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the
*arg*
or the name, for example

```
0	errno	coreutils:match not found	/x/
```

## EXAMPLES

Split a mail box at the lines that start a mail:

```
csplit -z mbox '/^From /' '{*}'
```

Split a file into the lines up to 1000, the ones up to 2000 and the rest:

```
csplit -s big.txt 1001 2001
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**csplit**
follows POSIX.1-2024 (Issue 8).
A size that cannot be written is an error as well, after which the pieces
are removed, unless
**-k**.
**-b**,
**-q**,
**-z**,
**--suppress-matched**,
**{\*}**
and the long forms are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**csplit**
9\.7:

- The pieces, the sizes and the exit status are the same.

- An invalid
  *format*
  is an error here also when a later
  **-b**
  replaces it.

- GNU
  **csplit**
  keeps the pieces when the sizes cannot be written.

- GNU
  **csplit**
  also takes the extensions of GNU in a
  *bre*,
  like
  **\\+**
  and
  **\\|**,
  and has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *csplit: '/x/': match not found*
  form of GNU.

## SEE ALSO

[**head**(1)](head.1.md),
[**split**(1)](split.1.md),
**regex**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**csplit**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/csplit.html>
