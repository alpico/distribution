# SPLIT(1)

## NAME

split - split a file into pieces

## SYNOPSIS

**split**
\[**-dex**\]
\[**-a** *suffix_length*\]
\[**-b**
*size* | **-C** *size* | **-l** *lines* | **-n** *chunks*\]
\[**-t** *sep*\]
\[<b>--additional-suffix=</b>*suffix*<b>\]</b>
\[**--verbose**\]
\[*file* \[*name*\]\]

## DESCRIPTION

**split**
copies the
*file*,
or the standard input without one or for
**-**,
into pieces of 1000 lines.
A piece is named
*name*,
which is
**x**
without one, and a suffix of two letters that counts from
**aa**
to
**zz**,
so that the pieces are
**xaa**,
**xab**
and so on.
When the suffixes run out, the pieces so far stay and
**split**
fails.

## OPTIONS

- **-l** *lines*\
  A piece has
  *lines*
  lines.

- **-b** *size*\
  A piece has
  *size*
  bytes.

- **-C** *size*\
  A piece has at most
  *size*
  bytes, up to the end of its last line if it has one.

- **-n** *chunks*\
  Make a number of pieces:
  *n*
  of the same size,
  <b>l/</b>*n*
  of whole lines, or
  <b>r/</b>*n*
  that deal out the lines in turn.
  With
  *k*<b>/</b>*n*,
  <b>l/</b>*k*<b>/</b>*n*
  or
  <b>r/</b>*k*<b>/</b>*n*
  only the piece
  *k*
  is written to the standard output.
  The suffixes are as long as the pieces need.

- **-e**\
  Make no empty pieces with
  **-n**.

- **-u**\
  Taken for GNU
  **split**;
  the lines go to the pieces at once anyway.

- **-t** *sep*\
  The lines end with the character
  *sep*
  instead of a newline.

- **-a** *suffix_length*\
  The suffixes have
  *suffix_length*
  characters.

- **-d**, **--numeric-suffixes**\[\
  <b>=</b>*from*\]
  The suffixes are decimal digits, starting at 0 or at
  *from*.

- **-x**, **--hex-suffixes**\[\
  <b>=</b>*from*\]
  The suffixes are hexadecimal digits.

- <b>--additional-suffix=</b>*suffix*\
  Put the
  *suffix*
  behind the names.

- **--verbose**\
  Write a line for every piece that is created.

The options have the long forms of GNU as well, like
**--lines**
for
**-l**.

A
*size*
is a number of bytes, and a unit behind it multiplies:
**b**
by 512,
**k**
or
**K**
by 1024,
**m**
or
**M**
by 1024 squared, and
**G**
and
**T**
by its powers, which become powers of 1000 with a
**B**
behind them, like
**KB**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All was written.

- **1**\
  An option was wrong, the file could not be read, a piece could not be
  written, or the suffixes ran out.

## DIAGNOSTICS

A wrong option or number gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
0	errno	coreutils:output file suffixes exhausted	big.log
```

## EXAMPLES

Cut a log into pieces of 10000 lines named
**log.aa**,
**log.ab**,
and so on:

```
split -l 10000 big.log log.
```

Cut an image into pieces of 100 MiB and put it together again:

```
split -b 100m disk.img disk.
cat disk.* > disk.img
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**split**
follows POSIX.1-2024 (Issue 8).
**-C**,
**-d**,
**-e**,
**-n**,
**-t**,
**-u**,
**-x**,
the units other than
**k**
and
**m**
of
**-b**,
**--additional-suffix**
and
**--verbose**
are extensions.

### GNU Coreutils

Compared with GNU
**split**
9\.7:

- The pieces, the output and the exit status are the same, apart from the end
  of the suffixes.

- Without
  **-a**
  GNU
  **split**
  makes the suffixes longer when they run out, so that
  **xyz**
  is followed by
  **xzaaa**.

- GNU
  **split**
  also has
  **--filter**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *split: output file suffixes exhausted*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md),
[**csplit**(1)](csplit.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**split**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/split.html>
