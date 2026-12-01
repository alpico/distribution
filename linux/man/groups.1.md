# GROUPS(1)

## NAME

groups - write the groups of the process or of users

## SYNOPSIS

**groups**
\[*user* ...\]

## DESCRIPTION

Without a
*user*,
**groups**
writes the names of the groups of the process in a line: the real group, the
effective one if it is another, and the supplementary ones.

For every
*user*
it writes a line with the name, a colon, the group of the user from
*/etc/passwd*,
and the groups of
*/etc/group*
that list the user as a member:

```
alice : staff wheel audio
```

A group without a name is written as its number.

## OPTIONS

None; an argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All groups were written.

- **1**\
  An option or a
  *user*
  was wrong, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the name, for example

```
0	errno	coreutils:no such user	nosuch
```

## EXAMPLES

Check whether the own process may use the docker socket:

```
groups | tr ' ' '\n' | grep -qx docker
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**groups**
utility;
**id -Gn**
is the portable form.

### GNU Coreutils

Compared with GNU
**groups**
9\.7:

- The output and the exit status are the same.

- GNU
  **groups**
  asks the C library, which also knows the users and groups of other
  databases like LDAP; here only the files count.

- GNU
  **groups**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *groups: 'nosuch': no such user*
  form of GNU.

## SEE ALSO

[**id**(1)](id.1.md),
**newgrp**(1),
**group**(5)
