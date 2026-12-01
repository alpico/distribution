# NOHUP(1)

## NAME

nohup - run a command that keeps running after a hangup

## SYNOPSIS

**nohup**
*utility*
\[*argument* ...\]

## DESCRIPTION

**nohup**
runs
*utility*
with its
*arguments*
and the hangup signal
**SIGHUP**
ignored, so that it keeps running when the terminal goes away.
The
*utility*
is looked for in
**PATH**.

An output on a terminal goes to the end of
**nohup.out**
in the current directory instead, or of
**\$HOME/nohup.out**
if that one cannot be opened, which a line on the error output tells.
A new
**nohup.out**
can only be read and written by its owner.
If neither one can be opened, the
*utility*
is not run.

An error output on a terminal goes where the output goes: into
**nohup.out**
as well, or into the file or pipe of the output.
If the output is closed, it goes into
**nohup.out**
by itself.

The input is left as it is, also on a terminal.

## OPTIONS

None.
A first argument of
**--**
is dropped.

## ENVIRONMENT

- **HOME**\
  The directory for
  **nohup.out**
  when the current one cannot have it.

- **PATH**\
  Where the
  *utility*
  is looked for.

## EXIT STATUS

- **126**\
  The
  *utility*
  was found but could not be run.

- **127**\
  The
  *utility*
  was not found or missing, or
  **nohup**
  failed, like when no
  **nohup.out**
  could be opened.

Otherwise the exit status of the
*utility*.

## DIAGNOSTICS

Errors are written to the standard error as one line of tab-separated fields:
the error number, the word
**errno**,
and the place of the failed call.

## EXAMPLES

Build in the background, also after logging out:

```
nohup make > build.log 2>&1 < /dev/null &
```

Run a command line of the shell:

```
nohup sh -c -- 'make && make install' &
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**nohup**
follows POSIX.1-2024 (Issue 8).
The standard allows the input on a terminal to be taken from another file;
this version does not change it.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**nohup**
9\.7:

- The outputs go to the same places, also with the output closed.

- GNU
  **nohup**
  takes the input from a file that cannot be read when it is on a terminal, and
  says so with
  *ignoring input*;
  this version leaves it.

- GNU
  **nohup**
  exits with 125 for its own errors, this version with 127, as POSIX asks.

- GNU
  **nohup**
  also has
  **--help**
  and
  **--version**,
  and its messages have the form
  *nohup: message*.

## SEE ALSO

**sh**(1),
**signal**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**nohup**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/nohup.html>
