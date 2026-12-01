# FMT(1)

## NAME

fmt - fill the lines of paragraphs

## SYNOPSIS

**fmt**
\[**-cstu**\]
\[**-w**
*width* | <b>-</b>*width*\]
\[**-g** *goal*\]
\[**-p** *prefix*\]
\[*file* ...\]

## DESCRIPTION

**fmt**
fills the words of the paragraphs of every
*file*,
or of the standard input without one or for
**-**,
into lines of at most 75 columns.
A paragraph is a run of lines that are not empty and have the same
indentation; empty lines stay.
The first line of a paragraph keeps its indentation, and the others take the
one of the second line.

The line breaks are the ones with the least sum of the squares of the
distances of the lines to the goal of 93 percent of the width, where the last
line counts only if it is longer, a break behind the end of a sentence costs
less, and a single word in the last line more.
A word that is longer than a line gets a line of its own.
The spaces between the words stay as they are, and a tab becomes a space.

## OPTIONS

- **-w** *width*, <b>-</b>*width*\
  Fill the lines to at most
  *width*
  columns.

- **-g** *goal*\
  Bring the lines close to
  *goal*
  columns.

- **-p** *prefix*\
  Fill only the lines that start with the
  *prefix*,
  maybe behind blanks, and put it in front of the new lines.
  The other lines are copied, and end a paragraph like empty ones.
  Blanks around the
  *prefix*
  do not count.

- **-c**\
  The first line of a paragraph may have another indentation than the others.

- **-t**\
  The first line must have another indentation than the second one.

- **-s**\
  Take every line as a paragraph of its own, which is only split.

- **-u**\
  Put one space between the words and two behind a sentence.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were filled.

- **1**\
  An option was wrong, a file could not be read, or the output could not be
  written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
what was wrong, and the name or the value, for example

```
0	errno	coreutils:invalid width	x
```

## EXAMPLES

Fill a text for a mail:

```
fmt -w 72 letter.txt
```

Fill the comment of a program, run from an editor:

```
fmt -w 60 -p //
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**fmt**
utility.

### GNU Coreutils

Compared with GNU
**fmt**
9\.7:

- Many paragraphs break at other places, as the weights of the line breaks are
  not the ones of GNU, and a tab between words becomes a space, where GNU keeps
  it without
  **-u**.

- GNU
  **fmt**
  also has the long forms like
  **--width**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *fmt: invalid width: 'x'*
  form of GNU.

## SEE ALSO

[**fold**(1)](fold.1.md),
[**pr**(1)](pr.1.md)
