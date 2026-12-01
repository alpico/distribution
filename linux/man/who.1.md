# WHO(1)

## NAME

who - show who is logged in

## SYNOPSIS

**who**
\[**-mTu**\]
\[**-abdHlprt**\]
\[*file*\]

**who**
\[**-mu**\]
**-s**
\[**-bHlprt**\]
\[*file*\]

**who**
**-q**
\[*file*\]

**who**
**am i**

## DESCRIPTION

**who**
writes a line for every user that is logged in, with the name, the terminal or
the seat, and the local time of the login:

```
alice    tty1         Oct 31 20:25
alice    pts/0        Nov  4 09:12 (10.0.0.1)
```

The users are the ones of the sessions of
**systemd-logind**,
or the records of the
*file*,
which has the form of utmp, like
*/var/log/wtmp*.
A
*file*
that cannot be read has no records, and
*/var/run/utmp*,
which systemd does not keep, stands for the sessions.

## OPTIONS

- **-a**\
  All of
  **-b**,
  **-d**,
  **-l**,
  **-p**,
  **-r**,
  **-t**,
  **-T**
  and
  **-u**.

- **-b**\
  The time of the boot.

- **-d**\
  The processes that ended, with their id, and how they ended.

- **-l**\
  The lines that wait for a login, as
  **LOGIN**.

- **-p**\
  The processes that init started.

- **-r**\
  The run level, with the one before.

- **-t**\
  The last change of the clock.

- **-u**\
  The users, with the time since their terminal was used, as
  **.**
  within the last minute and
  **old**
  after a day, and the process of the login.

- **-T**, **-w**\
  Whether a terminal takes messages:
  **+**
  when it does,
  **-**
  when not, and
  **?**
  when it is unknown.

- **-H**\
  Write a heading.

- **-m**\
  Only the terminal of the standard input, as do two operands like
  **am i**.

- **-q**\
  Only the names of the users and their number.

- **-s**\
  The short form, which is the default.

The options have the long forms of GNU as well, like
**--boot**
for
**-b**.
An argument of
**--**
ends the options.

## ENVIRONMENT

- **TZ**\
  The time zone of the local times, which is sent to the service of time zones
  **tzd**(1).
  Without it, the zone is the one of the service.

## EXIT STATUS

- **0**\
  The users were shown.

- **1**\
  An option was wrong, there was an operand too many, or the output could not
  be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name.

## EXAMPLES

Show the users with the time since they typed:

```
who -uH
```

Show the logins of the past:

```
who /var/log/wtmp
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**who**
follows POSIX.1-2024 (Issue 8).
**-w**
is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**who**
9\.7:

- The output and the exit status are the same, also for the records of a file.

- GNU
  **who**
  also has
  **--help**
  and
  **--version**;
  **--lookup**
  is taken here without an effect.

- The diagnostics have the form described above instead of the
  *who: invalid option -- 'x'*
  form of GNU.

## SEE ALSO

[**pinky**(1)](pinky.1.md),
[**users**(1)](users.1.md),
**w**(1),
**utmp**(5)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**who**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/who.html>
