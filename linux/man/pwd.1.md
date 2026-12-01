# PWD(1)

## NAME

pwd - write the pathname of the working directory

## SYNOPSIS

**pwd**
\[**-L**|**-P**\]

## DESCRIPTION

**pwd**
writes the absolute pathname of the current working directory on a line of
its own.

## OPTIONS

- **-L**\
  Write the logical pathname, the one the shell keeps in the environment
  variable
  **PWD**,
  which can go through symbolic links.
  It is taken when it is an absolute pathname without components of
  **.**
  or
  **..**
  and names the working directory; otherwise
  **pwd**
  behaves as with
  **-P**.
  This is the default.

- **-P**\
  Write the physical pathname, which the system gives and which has no symbolic
  links.

If both are given, the last one counts.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **PWD**\
  The logical pathname of the working directory, for
  **-L**.

## EXIT STATUS

- **0**\
  The pathname was written.

- **1**\
  An option was wrong, the working directory could not be found, or the output
  could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are reported as one line of tab-separated fields: the error
number, the word
**errno**,
and the place of the failed call.
Nothing is written to the standard output when the working directory cannot
be found.

## EXAMPLES

```
$ cd /tmp/link-to-real
$ pwd
/tmp/link-to-real
$ pwd -P
/tmp/real
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**pwd**
follows POSIX.1-2024 (Issue 8).
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**pwd**
9\.7:

- GNU
  **pwd**
  behaves as with
  **-P**
  by default, unless
  **POSIXLY_CORRECT**
  is set; this version takes
  **-L**
  as POSIX asks.
  With
  **POSIXLY_CORRECT**
  set, both give the same results.

- GNU
  **pwd**
  also has the long forms
  **--logical**,
  **--physical**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *pwd: message*
  form of GNU.

Most shells, among them
**sh**(1)
of linux.pico, have
**pwd**
built in.

## SEE ALSO

**sh**(1),
**getcwd**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**pwd**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/pwd.html>
