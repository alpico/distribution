# REALPATH(1)

## NAME

realpath - write the absolute name of a file

## SYNOPSIS

**realpath**
\[**-Eemq**\]
*file*
...

## DESCRIPTION

**realpath**
writes the absolute name of each
*file*
and a newline after it: the name from the root on, with all symbolic links in
it followed and without
**.**
and
**..**
parts.
A relative
*file*
starts at the current directory.

By default, as with
**-E**,
every part of the name but the last has to be there, and the last one may be
missing, but slashes at the end do not make it a directory that has to be
there.
A
*file*
that cannot be resolved gets a message on the standard error and an exit
status of 1, and the others are written anyway.

## OPTIONS

- **-E**\
  Every part but the last has to be there; this is the default.

- **-e**\
  Every part has to be there.

- **-m**\
  No part has to be there.

- **-q**\
  Write no messages.

The last one of
**-E**,
**-e**
and
**-m**
counts.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All names were written.

- **1**\
  An option was wrong, a
  *file*
  was missing or could not be resolved, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the file, for example

```
2	errno	realpath:canonicalize()	missing/file
```

for a directory that is not there.

## EXAMPLES

Write the absolute name of the current directory without links:

```
realpath .
```

Find the directory of a script, also when it is called by a link:

```
dir=$(dirname "$(realpath -e "$0")")
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**realpath**
follows POSIX.1-2024 (Issue 8).
More than one
*file*,
**-m**
and
**-q**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**realpath**
9\.7:

- The names that are written and the exit status are the same.

- GNU
  **realpath**
  has no
  **-E**,
  but behaves like it by default.

- GNU
  **realpath**
  also has
  **-L**
  and
  **-P**
  for the order of
  **..**
  and links,
  **-s**
  to keep the links,
  **-z**
  to end the names with a NUL byte,
  **--relative-to**
  and
  **--relative-base**,
  the long forms like
  **--canonicalize-existing**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *realpath: missing/file: No such file or directory*
  form of GNU.

## SEE ALSO

[**dirname**(1)](dirname.1.md),
[**readlink**(1)](readlink.1.md),
**realpath**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**realpath**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/realpath.html>
