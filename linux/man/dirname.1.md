# DIRNAME(1)

## NAME

dirname - return the directory part of a pathname

## SYNOPSIS

**dirname**
\[**-z**\]
*string* ...

## DESCRIPTION

**dirname**
writes the pathname of the directory that contains the last component of each
*string*,
on a line of its own.
It works on the text only and does not look at the file system.

Trailing slashes are not counted.
The result is the text in front of the last component without the slashes
between them, so that
**dirname x///y**
writes
**x**.
Components of
**..**
stay.
A
*string*
without a slash, and an empty one, give
**.**,
and a
*string*
that begins with a slash and has nothing in front of its last component gives
**/**,
also for
**///x**.
Two slashes at the start stay when a component follows them:
**dirname //x/y**
writes
**//x**.

## OPTIONS

- **-z**\
  End each result with a null byte instead of a newline.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The results were written.

- **1**\
  An option was wrong, the operand was missing, or the output could not be
  written.

## DIAGNOSTICS

A wrong option or a missing operand gives the line
*invalid argument*
and the usage.
A failed write is reported as one line of tab-separated fields: the error
number, the word
**errno**,
and the place of the failed call.

## EXAMPLES

```
$ dirname /usr/include/stdio.h
/usr/include
$ dirname /usr/
/
$ dirname stdio.h
.
$ dirname a/b/../c
a/b/..
```

Change to the directory of a script:

```
cd -- "$(dirname -- "$0")"
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**dirname**
follows POSIX.1-2024 (Issue 8).
The standard leaves it unspecified whether redundant slashes are removed; this
version removes the ones in front of the last component, like GNU
**dirname**,
and keeps the others.
More than one operand and the option
**-z**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**dirname**
9\.7:

- The results are the same, also for strings with slashes in a row.

- GNU
  **dirname**
  also has the long forms
  **--zero**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *dirname: message*
  form of GNU.

## SEE ALSO

[**basename**(1)](basename.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**dirname**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/dirname.html>
