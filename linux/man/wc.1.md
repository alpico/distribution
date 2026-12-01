# WC(1)

## NAME

wc - count the lines, words and bytes of files

## SYNOPSIS

**wc**
\[**-clmwL**\]
\[*file* ...\]

## DESCRIPTION

**wc**
counts the newlines, the words and the bytes of each
*file*
and writes them on a line, followed by the name of the file.
Without
*file*
operands, it reads the standard input and writes no name; an operand of
**-**
stands for the standard input as well.

The counts are separated by single spaces and come in the order lines, words,
characters, bytes and the length of the longest line, as far as they are
selected.
For more than one
*file*,
a last line has the totals and the word
**total**,
also when some of the files could not be read.

A word is a sequence of characters that are not white space.

## OPTIONS

Without an option,
**wc**
writes the lines, the words and the bytes.
With options, it writes only what they select.

- **-c**\
  The number of bytes.

- **-l**\
  The number of newlines.

- **-m**\
  The number of characters.
  They are the ones of UTF-8 when the locale says so, that is when the first of
  **LC_ALL**,
  **LC_CTYPE**
  and
  **LANG**
  that is set and not empty names UTF-8, like
  **de_DE.UTF-8**;
  otherwise every byte is a character, as in the POSIX locale.

- **-w**\
  The number of words.

- **-L**\
  The length of the longest line, where a tab goes to the next multiple of 8 and
  a backspace goes one back.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **LC_ALL**, **LC_CTYPE**, **LANG**\
  Whether the characters of
  **-m**
  are the ones of UTF-8.

## EXIT STATUS

- **0**\
  All files were counted.

- **1**\
  An option was wrong, a file could not be opened or read, or the output could
  not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the file.

## EXAMPLES

```
$ wc notes
3 12 70 notes
$ wc -l *.c
120 main.c
45 util.c
165 total
$ printf 'h\303\251llo\n' | LC_ALL=C.UTF-8 wc -m
6
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**wc**
follows POSIX.1-2024 (Issue 8).
Of the locales it knows only whether the characters are the ones of UTF-8,
which is what
**-m**
needs; the word separators are the white space of ASCII.
**-L**
is an extension, and so is taking
**-**
for the standard input.

### GNU Coreutils

Compared with GNU
**wc**
9\.7:

- GNU
  **wc**
  right-aligns the counts in columns of the same width; this version writes them
  with single spaces, so that the numbers are the same but the blanks between
  them differ.

- GNU
  **wc**
  also has
  **--files0-from**,
  **--total**,
  the long forms like
  **--lines**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *wc: name: message*
  form of GNU, and the total line says
  **total**
  in every locale.

## SEE ALSO

[**cat**(1)](cat.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**wc**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/wc.html>
