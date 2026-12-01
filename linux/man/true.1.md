# TRUE(1)

## NAME

true, false - return a true or a false value

## SYNOPSIS

**true**
\[*argument* ...\]

**false**
\[*argument* ...\]

## DESCRIPTION

**true**
does nothing and exits with the status 0, which the shell takes for true.
**false**
does nothing and exits with the status 1, which the shell takes for false.

Both ignore their arguments, read nothing and write nothing.

Most shells, among them
**sh**(1)
of linux.pico, have
**true**
and
**false**
built in; the built-in commands give the same status.

## OPTIONS

None.
Every argument is ignored, including
**--**,
**--help**
and
**--version**.

## EXIT STATUS

- **0**\
  **true**,
  always.

- **1**\
  **false**,
  always.

## EXAMPLES

Run a command until it is stopped:

```
while true
do
	command
done
```

Let a command that may fail not end a script that runs with
**set -e**:

```
rm stale.lock || true
```

Turn a step of a script off by putting
**false**
in front of it:

```
if false; then
	expensive_check
fi
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**true**
and
**false**
follows POSIX.1-2024 (Issue 8).
The standard asks
**true**
to exit with 0 and
**false**
to exit with a status from 1 to 125; it gives neither of them options or
operands, and asks
**true**
to accept and discard a first argument of
**--**.
Ignoring every argument meets this.

The special built-in
**:**
(colon) of the shell is like
**true**,
but a redirection error with it ends a shell that is not interactive, and
variable assignments in front of it stay set.

### GNU Coreutils

Compared with GNU
**true**
and
**false**
9\.7:

- GNU
  **true**
  and
  **false**
  write their help for a single argument of
  **--help**
  and their version for
  **--version**;
  this version ignores these arguments as well.
  In both versions the exit status does not change, so that
  **false --help**
  still exits with 1.

## SEE ALSO

**sh**(1),
[**test**(1)](test.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**true**
and the
**false**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/true.html>\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/false.html>
