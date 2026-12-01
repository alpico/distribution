# LOGNAME(1)

## NAME

logname - write the login name of the user

## SYNOPSIS

**logname**

## DESCRIPTION

**logname**
writes the name of the user who logged in to start the session, on a line of
its own.
The user is the one that the kernel keeps for the session in
**/proc/self/loginuid**,
and the name is the one of that user in
**/etc/passwd**.

The name does not change with
**su**(1)
or
**sudo**(8),
and the environment variable
**LOGNAME**
is not looked at.
Without a session, as for a program that a service starts, or without a
name for its user, there is no login name, which is an error.

## OPTIONS

None.

## EXIT STATUS

- **0**\
  The login name was written.

- **1**\
  An operand was given, there is no login name, a file could not be read, or
  the output could not be written.

## DIAGNOSTICS

An operand gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and what it is about, like
*no login name*
with the number 0.

## EXAMPLES

```
$ sudo -i
# logname
alice
# id -un
root
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**logname**
follows POSIX.1-2024 (Issue 8): the name is the one that
**getlogin**(3)
gives, and without one it writes a diagnostic and exits with 1.
**LOGNAME**
is ignored, as the standard asks.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**logname**
9\.7:

- The results are the same in a login session.

- GNU
  **logname**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *logname: message*
  form of GNU.

## SEE ALSO

[**id**(1)](id.1.md),
[**who**(1)](who.1.md),
[**whoami**(1)](whoami.1.md),
**getlogin**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**logname**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/logname.html>
