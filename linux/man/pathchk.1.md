# PATHCHK(1)

## NAME

pathchk - check whether file names are valid and portable

## SYNOPSIS

**pathchk**
\[**-pP**\]
\[**--portability**\]
*name*
...

## DESCRIPTION

**pathchk**
checks each
*name*
and writes a message for each one that fails.

By default a
*name*
is valid if the system finds the file, or else if it gets as far as a part
that is missing and no part is longer than 255 bytes.
A name that is too long, a part that is too long and a directory that cannot
be searched fail.

## OPTIONS

- **-p**\
  Check instead that the
  *name*
  is not empty, has only the letters, digits,
  **.**,
  **\_**,
  **-**
  and
  **/**,
  is at most 255 bytes long and has no part longer than 14 bytes, the limits
  that hold on every POSIX system.

- **-P**\
  Also check that the
  *name*
  is not empty and that no part starts with
  **-**.

- **--portability**\
  The same as
  **-p -P**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All names passed the checks.

- **1**\
  An option was wrong, no
  *name*
  was given, or a name failed.

## DIAGNOSTICS

A wrong option or a missing operand gives the line
*invalid argument*
and the usage.
A failed name is written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the name or the limit, for example

```
0	errno	coreutils:leading '-' in a component of file name	-x
```

## EXAMPLES

Check that a name can be used on any POSIX system:

```
pathchk -p -P "$name"
```

Check the names of the files in a directory tree:

```
find . -exec pathchk --portability {} +
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**pathchk**
follows POSIX.1-2024 (Issue 8).
The 255 bytes of a name with
**-p**
leave room for the zero behind it in the 256 of {\_POSIX_PATH_MAX}.
**--portability**
is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**pathchk**
9\.7:

- The names that fail and the exit status are the same.

- GNU
  **pathchk**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *pathchk: leading '-' in a component of file name '-x'*
  form of GNU.

## SEE ALSO

[**basename**(1)](basename.1.md),
[**dirname**(1)](dirname.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**pathchk**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pathchk.html>
