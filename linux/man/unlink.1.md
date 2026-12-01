# UNLINK(1)

## NAME

unlink - remove a name of a file

## SYNOPSIS

**unlink**
*file  ...*

## DESCRIPTION

**unlink**
removes the name
*file*
with the system call
**unlink**(2).
The file goes when it has no other name and nobody has it open.
A directory cannot be removed this way.

More than one
*file*
are removed in the order given; the first one that cannot be removed is
reported and ends
**unlink**.

## OPTIONS

None.
A first argument of
**--**
is dropped.

## EXIT STATUS

- **0**\
  The names were removed.

- **1**\
  A
  *file*
  was missing, or a name could not be removed.

## DIAGNOSTICS

A missing operand gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name.

## EXAMPLES

```
unlink data.backup
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**unlink**
follows POSIX.1-2024 (Issue 8), where it is part of the XSI option and takes
one
*file*;
more than one is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**unlink**
9\.7:

- GNU
  **unlink**
  takes exactly one
  *file*
  and gives its usage for more; this version removes them all.

- GNU
  **unlink**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *unlink: cannot unlink 'a': message*
  form of GNU.

## SEE ALSO

[**link**(1)](link.1.md),
[**rm**(1)](rm.1.md),
**unlink**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**unlink**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/unlink.html>
