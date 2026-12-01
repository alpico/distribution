# TTY(1)

## NAME

tty - write the name of the terminal

## SYNOPSIS

**tty**
\[**-s**\]

## DESCRIPTION

**tty**
writes the pathname of the terminal that is open as the standard input, or
**not a tty**
when the standard input is not a terminal.
The name is the one that
**/proc/self/fd/0**
points to, when it is the same terminal.

## OPTIONS

- **-s**\
  Write nothing; only the exit status tells whether the standard input is a
  terminal.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The standard input is a terminal.

- **1**\
  The standard input is not a terminal.

- **2**\
  An option was wrong, the name of the terminal could not be found, or the
  output could not be written.

- **3**\
  The link to the terminal could not be read.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
and the place of the failed call.

## EXAMPLES

```
$ tty
/dev/pts/2
$ tty < /dev/null
not a tty
```

Ask only when there is somebody to answer:

```
if tty -s; then
	printf "Continue? "
	read answer
fi
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**tty**
follows POSIX.1-2024 (Issue 8).
**-s**
is an extension, which the standard had until Issue 5.
The name is found with the
**/proc**
file system, which has to be mounted.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**tty**
9\.7:

- The output and the statuses 0, 1 and 2 are the same; GNU
  **tty**
  exits with 3 for an output that cannot be written, this version with 2.

- GNU
  **tty**
  also has the long form
  **--silent**,
  **--help**
  and
  **--version**.

## SEE ALSO

[**test**(1)](test.1.md),
**ttyname**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**tty**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/tty.html>
