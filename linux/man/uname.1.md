# UNAME(1)

## NAME

uname - write information about the system

## SYNOPSIS

**uname**
\[**-asnrvmpio**\]

## DESCRIPTION

**uname**
writes the fields of the system that the options select, on one line,
separated by single spaces.
Without an option, it writes the name of the operating system, as with
**-s**.
The fields come in the order of the options below, whatever order they are
given in.

## OPTIONS

- **-s**\
  The name of the operating system, like
  **Linux**.

- **-n**\
  The name of the node in the network, the host name.

- **-r**\
  The release of the operating system.

- **-v**\
  The version of the release, like the date it was built.

- **-m**\
  The type of the hardware, like
  **x86_64**.

- **-p**\
  The processor:
  **unknown**.

- **-i**\
  The hardware platform:
  **unknown**.

- **-o**\
  The operating system as a whole:
  **alpico**.

- **-a**\
  All of them but
  **-p**
  and
  **-i**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The fields were written.

- **1**\
  An option or an operand was given that is not known, the system did not give
  the fields, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and what it is about.

## EXAMPLES

```
$ uname
Linux
$ uname -sr
Linux 6.12.113+deb13-amd64
$ uname -m
x86_64
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**uname**
follows POSIX.1-2024 (Issue 8).
**-p**,
**-i**
and
**-o**
are extensions, and the field of
**-o**
comes at the end of the line of
**-a**,
where the standard allows further fields.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**uname**
9\.7:

- The fields are the same but the one of
  **-o**,
  which is
  **GNU/Linux**
  with GNU and
  **alpico**
  here.

- GNU
  **uname**
  also has the long forms like
  **--all**,
  **--help**
  and
  **--version**.

## SEE ALSO

**hostname**(1),
**uname**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**uname**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/uname.html>
