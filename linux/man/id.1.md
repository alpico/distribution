# ID(1)

## NAME

id - write the IDs of a user

## SYNOPSIS

**id**
\[*user*\]

**id**
**-G**
\[**-n**\]
\[*user*\]

**id**
**-g**
\[**-nr**\]
\[*user*\]

**id**
**-u**
\[**-nr**\]
\[*user*\]

## DESCRIPTION

**id**
writes the user ID, the group ID and the other groups of the process, or of
the
*user*,
a name or a number from
**/etc/passwd**,
in the form

```
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo)
```

with the effective IDs as
**euid=**
and
**egid=**
behind the group ID when they are others.
A number without a name is written alone.
The other groups of a
*user*
are the ones of
**/etc/group**
that list it as a member.

## OPTIONS

- **-G**\
  Write only the numbers of all groups, apart by spaces.

- **-g**\
  Write only the number of the effective group.

- **-u**\
  Write only the number of the effective user.

- **-n**\
  Write names instead of the numbers, with
  **-G**,
  **-g**
  or
  **-u**.

- **-r**\
  Write the real ID instead of the effective one, with
  **-g**
  or
  **-u**.

An argument of
**--**
ends the options.

## FILES

- **/etc/passwd**\
  The names and the numbers of the users and their login groups.

- **/etc/group**\
  The names and the numbers of the groups and their members.

## EXIT STATUS

- **0**\
  The IDs were written.

- **1**\
  An option was wrong, the
  *user*
  is not there, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the name, for example

```
0	errno	coreutils:no such user	bob
```

## EXAMPLES

Check in a script whether it runs as root:

```
[ "$(id -u)" -eq 0 ] || exit 1
```

Write the names of the groups of a user:

```
id -Gn alice
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**id**
follows POSIX.1-2024 (Issue 8).
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**id**
9\.7:

- The output and the exit status are the same in the POSIX locale.

- GNU
  **id**
  takes more than one
  *user*,
  translates the words of its output by the locale, and also has
  **-a**
  which does nothing,
  **-z**
  to end the names with a NUL byte,
  **-Z**
  for SELinux, the long forms like
  **--groups**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *id: 'bob': no such user*
  form of GNU.

## SEE ALSO

[**groups**(1)](groups.1.md),
[**logname**(1)](logname.1.md),
[**whoami**(1)](whoami.1.md),
**passwd**(5),
**group**(5)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**id**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/id.html>
