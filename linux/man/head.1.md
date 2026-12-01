# HEAD(1)

## NAME

head - copy the first part of files

## SYNOPSIS

**head**
\[**-c**
*number*|**-n**
*number*\]
\[**-q**|**-v**\]
\[*file* ...\]

## DESCRIPTION

**head**
copies the start of each
*file*
to the standard output: the first 10 lines without an option.
Without
*file*
operands, or for an operand of
**-**,
it reads the standard input.
A file that is shorter is copied as a whole.

For more than one
*file*,
each one has a header line

```
==> file <==
```

in front of it, and an empty line before the headers but the first one.

A file that cannot be opened or read is reported, and
**head**
goes on with the next one.

## OPTIONS

- **-c** *number*, <b>--bytes=</b>*number*\
  Copy the first
  *number*
  bytes.

- **-n** *number*, <b>--lines=</b>*number*\
  Copy the first
  *number*
  lines.

- **-q**, **--quiet**, **--silent**\
  Write no headers.

- **-v**, **--verbose**\
  Write a header also for a single file.

The
*number*
is a decimal integer from 0 on.
If both
**-c**
and
**-n**
are given, the last one counts.
Options and operands can come in any order; an argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were copied.

- **1**\
  An option was wrong, or a file could not be opened, read or written.

## DIAGNOSTICS

Errors are written to the standard error as one line of tab-separated fields:
the error number, the word
**errno**,
the place of the failed call, and the name of the file or the argument, for
example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

The first ten lines of all files in the directory:

```
head -- *
```

The first line of each file, without headers:

```
head -q -n 1 *.txt
```

The first kilobyte of a file:

```
head -c 1024 data
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**head**
follows POSIX.1-2024 (Issue 8).
The options
**-q**,
**-v**
and the long forms are extensions.
The form
<b>-</b>*number*
of earlier versions of the standard is not supported.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**head**
9\.7:

- GNU
  **head**
  also takes negative counts, which leave out the last lines or bytes, and
  suffixes like
  **K**
  or
  **M**
  for multiples; this version takes neither and reports the number as not valid.

- GNU
  **head**
  also takes
  <b>-</b>*number*
  for
  **-n**
  *number*,
  which POSIX no longer has; this version gives the usage for it.

- The header of the standard input is
  **==> - \<==**
  here and
  **==> standard input \<==**
  with GNU.

- GNU
  **head**
  also has
  **-z**
  for lines that end with a null byte,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *head: message*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md),
**sed**(1),
[**tail**(1)](tail.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**head**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/head.html>
