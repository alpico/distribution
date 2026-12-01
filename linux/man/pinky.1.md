# PINKY(1)

## NAME

pinky - a lightweight finger: show the users that are logged in

## SYNOPSIS

**pinky**
\[**-fhiqsw**\]
\[*user* ...\]

**pinky**
**-l**
\[**-bhp**\]
*user*
\[*user* ...\]

## DESCRIPTION

In the short format,
**pinky**
writes a line for every seat and terminal of the sessions of
**systemd-logind**,
or of the given
*user*s,
with the login name, the full name from
*/etc/passwd*,
a
**\***
in front of a terminal that takes no messages and a
**?**
where that is not known, the time since the terminal was used, the local time
of the login and the remote host:

```
Login    Name                 TTY      Idle   When         Where
alice    Alice               *tty1            Oct 31 19:25
alice    Alice                pts/0    00:03  Nov  4 09:12 10.0.0.1
```

In the long format of
**-l**,
it writes for every
*user*
the login name, the full name, the home directory, the shell, and the
files
*.project*
and
*.plan*
of the home directory.

## OPTIONS

- **-s**\
  The short format, the default.

- **-f**\
  Leave out the heading.

- **-w**\
  Leave out the full name.

- **-i**\
  Leave out the full name and the remote host.

- **-q**\
  Leave out the full name, the remote host and the idle time.

- **-l**\
  The long format.

- **-b**\
  Leave out the home directory and the shell.

- **-h**\
  Leave out the
  *.project*
  file.

- **-p**\
  Leave out the
  *.plan*
  file.

The options come before the operands.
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
  An option was wrong, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.

## EXAMPLES

Show who is logged in without the hosts:

```
pinky -i
```

Show the plan of a user:

```
pinky -l -b -h alice
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**pinky**
utility.

### GNU Coreutils

Compared with GNU
**pinky**
9\.7:

- The output and the exit status are the same.

- GNU
  **pinky**
  also takes options after the operands.

- GNU
  **pinky**
  also has
  **--lookup**
  for the canonical names of the remote hosts,
  **--help**
  and
  **--version**.

- GNU
  **pinky**
  asks the C library, which also knows the users of other databases like
  LDAP; here only
  */etc/passwd*
  counts.

## SEE ALSO

[**who**(1)](who.1.md),
[**users**(1)](users.1.md),
**finger**(1)
