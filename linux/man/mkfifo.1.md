# MKFIFO(1)

## NAME

mkfifo - make FIFOs

## SYNOPSIS

**mkfifo**
\[**-m** *mode*\]
*file*
...

## DESCRIPTION

**mkfifo**
makes each
*file*
as a FIFO, a named pipe, in the order of the operands.
What one process writes into a FIFO, another one reads from it.

Without
**-m**
a FIFO gets the mode 666 without the bits of the umask.
An error with one
*file*
is told, and the others are made anyway.

## OPTIONS

- **-m** *mode*\
  Give the FIFOs this
  *mode*,
  whatever the umask is.
  It is an octal number, like
  **600**,
  or the symbolic changes of
  [**chmod**(1)](chmod.1.md)
  to the mode
  **a=rw**,
  like
  **go-w**
  or
  **u=rw,go=**.
  Without
  **u**,
  **g**,
  **o**
  or
  **a**
  in front, the changes leave out the bits of the umask.
  Bits other than the ones of the permissions are refused.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All FIFOs were made.

- **1**\
  An option or a mode was wrong, a
  *file*
  was missing, or a FIFO could not be made.

## DIAGNOSTICS

A wrong option or a missing operand gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the file, for example

```
17	errno	mkfifo:mknod()	f
```

for a file that is there.

## EXAMPLES

Pass the output of one command to another one that is started apart:

```
mkfifo pipe
gzip -c < pipe > out.gz &
tar cf pipe dir
```

Make a FIFO that only the owner can use:

```
mkfifo -m 600 private
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**mkfifo**
follows POSIX.1-2024 (Issue 8).
The FIFO of
**-m**
is made with the mode and the umask, and then gets the mode, so that it is
never less restricted than the mode, as the standard asks.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**mkfifo**
9\.7:

- The FIFOs that are made, their modes and the exit status are the same,
  also with the umasks 000, 027 and 077 and the symbolic modes.

- GNU
  **mkfifo**
  also has
  **-Z**
  and
  **--context**
  for SELinux, the long form
  **--mode**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *mkfifo: cannot create fifo 'f': File exists*
  form of GNU.

## SEE ALSO

[**chmod**(1)](chmod.1.md),
[**mknod**(1)](mknod.1.md),
**mkfifo**(3),
**fifo**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**mkfifo**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkfifo.html>
