# TIMEOUT(1)

## NAME

timeout - run a command with a time limit

## SYNOPSIS

**timeout**
\[**-fp**\]
\[**-k** *time*\]
\[**-s** *signal*\]
*duration*
*utility*
\[*argument* ...\]

## DESCRIPTION

**timeout**
runs
*utility*
with its
*arguments*
in a child, which leads a process group of its own unless
**-f**,
and waits for it.
When the
*duration*
is over before the child ended,
**timeout**
sends the signal of
**-s**,
or
**SIGTERM**
without it, to that process group, so that the processes the
*utility*
started get it as well, and a
**SIGCONT**
after it, so that stopped ones get it too.

A
*duration*
is a decimal number with an optional fraction after a dot and an optional
unit:
**s**
for seconds, which is the default,
**m**
for minutes,
**h**
for hours or
**d**
for days.
A
*duration*
of zero is no limit.

A signal that ends a process when it is not caught, like
**SIGINT**
or
**SIGHUP**,
does not end
**timeout**
but goes on to the process group in the same way, and counts as the first
signal for
**-k**.
**timeout**
blocks
**SIGTTIN**
and
**SIGTTOU**,
so that they do not stop it.
The
*utility*
gets the signal mask and the dispositions that
**timeout**
got, but the signal of
**-s**
with its default action.

## OPTIONS

- **-f**\
  Send the signals to the child alone, which stays in the process group of
  **timeout**,
  where it can use the terminal; the processes it started do not get them.

- **-k** *time*\
  Send a
  **SIGKILL**
  when the child did not end in this
  *time*
  after the first signal, a
  *duration*
  as above.

- **-p**\
  Give the exit status of the
  *utility*
  also when the time was over, instead of 124.

- **-s** *signal*\
  Send this
  *signal*
  instead of
  **SIGTERM**:
  a name like
  **KILL**
  or
  **SIGKILL**,
  in upper or lower case, or a number.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **PATH**\
  Where the
  *utility*
  is looked for.

## EXIT STATUS

- **124**\
  The time was over, and
  **-p**
  was not given.

- **125**\
  An option or the
  *duration*
  was wrong, the
  *duration*
  or the
  *utility*
  was missing, or
  **timeout**
  failed.

- **126**\
  The
  *utility*
  was found but could not be run.

- **127**\
  The
  *utility*
  was not found.

Otherwise the exit status of the
*utility*.
When the
*utility*
ended by a signal,
**timeout**
ends by the same signal, without a core file.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
and the place of the failed call or what was wrong, for example

```
0	errno	timeout:invalid duration
```

## EXAMPLES

Give a test at most a minute:

```
timeout 1m make check
```

Ask a process to end after 10 seconds, and kill it 5 seconds later if it
did not:

```
timeout -k 5 10 ./server
```

Tell apart whether a command failed or was too slow:

```
timeout 2.5 ping -c 1 host
case $? in 0) echo up ;; 124) echo slow ;; *) echo down ;; esac
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**timeout**
follows POSIX.1-2024 (Issue 8).
Of the ways the standard allows to reach the processes the
*utility*
started, the process group is taken, but it is the one of the child, not
the one of
**timeout**,
so that
**timeout**
itself does not get the signals it sends.
After the
**SIGKILL**
of
**-k**
the exit status is 124, which the standard allows.
The standard asks
**timeout**
to ignore
**SIGTTIN**
and
**SIGTTOU**;
it blocks them, which has the same effect on reading and writing the
terminal, and the
*utility*
gets them as
**timeout**
got them.
**SIGALRM**
counts as the end of the time.
A signal number for
**-s**
is an extension.
A
*utility*
is looked for like
**execvp**(3)
does it.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**timeout**
9\.7:

- GNU
  **timeout**
  makes itself the leader of the process group, so that a
  **SIGKILL**
  by
  **-s**
  or
  **-k**
  ends it as well, with the status 137 instead of 124.

- GNU
  **timeout**
  passes on only some signals, and dies by others like
  **SIGUSR1**
  without telling the
  *utility*;
  this version passes on all that end a process.

- GNU
  **timeout**
  gives the
  *utility*
  the default action for the signals it catches, also for ones that were
  ignored, like
  **SIGINT**
  in a job in the background; this version keeps them ignored, as POSIX asks.

- GNU
  **timeout**
  takes
  **0**
  for
  **-s**;
  this version refuses it.

- The
  **-f**
  of GNU
  **timeout**
  is
  **--foreground**,
  which also leaves the children of the
  *utility*
  alone, and like here the
  *utility*
  in the process group of
  **timeout**,
  where it can use the terminal.

- GNU
  **timeout**
  also has
  **-v**,
  the long forms like
  **--signal**,
  **--help**
  and
  **--version**,
  and takes numbers like
  **1e2**
  as
  *duration*.

- The diagnostics have the form described above instead of the
  *timeout: invalid time interval 'x'*
  form of GNU.

## SEE ALSO

**kill**(1),
[**sleep**(1)](sleep.1.md),
**execvp**(3),
**signal**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**timeout**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/timeout.html>
