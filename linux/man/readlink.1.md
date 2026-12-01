# READLINK(1)

## NAME

readlink - write the target of a symbolic link

## SYNOPSIS

**readlink**
\[**-efmnqsv**\]
*file*
...

## DESCRIPTION

**readlink**
writes the target of each symbolic link
*file*
as it is stored, without following it, and a newline after it.
A
*file*
that is no symbolic link, or that is not there, gets a message on the
standard error and an exit status of 1, but the others are written anyway.

With
**-e**,
**-f**
or
**-m**
the absolute name of the
*file*
is written instead, with all symbolic links in it followed and without
**.**
and
**..**
parts.

## OPTIONS

- **-e**\
  Write the absolute name; every part of it has to be there.

- **-f**\
  Write the absolute name; every part but the last has to be there.

- **-m**\
  Write the absolute name; no part has to be there.

- **-n**\
  Write no newline after the name.
  With more than one
  *file*
  the newlines are written anyway.

- **-q**, **-s**\
  Write no messages.

- **-v**\
  Write the messages, which is the default.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All names were written.

- **1**\
  An option was wrong, a
  *file*
  was missing, a name could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the file, for example

```
22	errno	readlink:readlink()	file
```

for a file that is no symbolic link.

## EXAMPLES

Write where a link points to:

```
readlink /usr/bin/vi
```

Find the directory of a script, also when it is called by a link:

```
dir=$(dirname "$(readlink -f "$0")")
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**readlink**
follows POSIX.1-2024 (Issue 8).
More than one
*file*
and the options other than
**-n**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**readlink**
9\.7:

- The names that are written and the exit status are the same.

- GNU
  **readlink**
  writes no message for a file that is no symbolic link, unless
  **-v**;
  this version does, as POSIX asks.

- GNU
  **readlink**
  also has
  **-z**
  to end the names with a NUL byte, the long forms like
  **--canonicalize**,
  **--help**
  and
  **--version**,
  and warns when
  **-n**
  is given with more than one
  *file*.

- The diagnostics have the form described above instead of the
  *readlink: file: Invalid argument*
  form of GNU.

## SEE ALSO

[**ln**(1)](ln.1.md),
[**realpath**(1)](realpath.1.md),
**readlink**(2),
**symlink**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**readlink**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/readlink.html>
