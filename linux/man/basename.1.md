# BASENAME(1)

## NAME

basename - return the last component of a pathname

## SYNOPSIS

**basename**
*string*
\[*suffix*\]

**basename**
\[**-az**\]
\[**-s** *suffix*\]
*string* ...

## DESCRIPTION

**basename**
writes the last component of the pathname
*string*
on a line of its own.
It works on the text only and does not look at the file system.

The result follows these steps:

1. Trailing slashes are removed.
   A string of only slashes, including
   **//**,
   gives
   **/**.

2. Everything up to and including the last remaining slash is removed.

3. If a
   *suffix*
   is given and the result ends with it without being equal to it, the suffix is
   removed.

An empty
*string*
gives an empty line.

With
**-a**
or
**-s**,
every operand is a
*string*,
and each result is written on a line of its own.

## OPTIONS

- **-a**\
  Take every operand as a
  *string*.

- **-s** *suffix*\
  Remove
  *suffix*
  from every result; implies
  **-a**.

- **-z**\
  End each result with a null byte instead of a newline.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The results were written.

- **1**\
  An option or the number of operands was wrong, or the output could not be
  written.

## DIAGNOSTICS

A wrong option or a missing or extra operand gives the line
*invalid argument*
with the argument, and the usage.
A failed write is reported as one line of tab-separated fields: the error
number, the word
**errno**,
and the place of the failed call.

## EXAMPLES

```
$ basename /usr/include/stdio.h
stdio.h
$ basename /usr/include/stdio.h .h
stdio
$ basename /usr/lib/
lib
$ basename -s .c main.c util.c
main
util
```

Compile a file under the name of its source without the suffix:

```
cc -o "$(basename -- "$1" .c)" "$1"
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**basename**
follows POSIX.1-2024 (Issue 8).
Where the standard leaves the choice to the implementation, an empty
*string*
gives an empty line rather than
**.**,
and
**//**
gives
**/**.
The options
**-a**,
**-s**
and
**-z**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**basename**
9\.7:

- The results are the same, also for the empty string and for strings of
  slashes.

- GNU
  **basename**
  also has the long forms
  **--multiple**,
  **--suffix**,
  **--zero**,
  **--help**
  and
  **--version**;
  this version has only the short options.

- The diagnostics have the form described above instead of the
  *basename: message*
  form of GNU.

## SEE ALSO

[**dirname**(1)](dirname.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**basename**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/basename.html>
