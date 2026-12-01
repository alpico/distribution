# USERS(1)

## NAME

users - write the names of the users that are logged in

## SYNOPSIS

**users**
\[*file*\]

## DESCRIPTION

**users**
writes the names of the users of the sessions of
**systemd-logind**
sorted in a line, once for every seat and terminal of a session, or the ones
of the logins of the
*file*,
which has the form of utmp, like
*/var/log/wtmp*.
A
*file*
that cannot be read has no logins, and
*/var/run/utmp*,
which systemd does not keep, stands for the sessions.

## OPTIONS

None; an argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The names were written.

- **1**\
  An option was wrong, there was more than one
  *file*,
  or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the argument.

## EXAMPLES

Count the sessions of the users:

```
users | tr ' ' '\n' | uniq -c
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**users**
utility.

### GNU Coreutils

Compared with GNU
**users**
9\.7:

- The output and the exit status are the same, also for the logins of a file.

- GNU
  **users**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *users: extra operand 'b'*
  form of GNU.

## SEE ALSO

[**who**(1)](who.1.md),
[**pinky**(1)](pinky.1.md),
**utmp**(5)
