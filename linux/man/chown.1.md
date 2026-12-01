# CHOWN(1)

## NAME

chown - change the owner and the group of files

## SYNOPSIS

**chown**
\[**-hx**\]
\[**-R**
\[**-H**|**-L**|**-P**\]\]
*owner*\[:*group*\]
*file*
...

## DESCRIPTION

**chown**
gives each
*file*
the
*owner*
and the
*group*,
which are names from
**/etc/passwd**
and
**/etc/group**
or numbers.
*owner*<b>:</b>
without a group takes the login group of the
*owner*,
<b>:</b>*group*
keeps the owner, and a single
**:**
changes nothing.
A symbolic link is followed, and its target changes, unless
**-h**.
Only a privileged user can give a file away.

## OPTIONS

- **-h**\
  Change a symbolic link itself instead of its target.

- **-R**\
  Change the files in directories as well, all the way down.
  The symbolic links found there change themselves, as with
  **-P**.

- **-H**\
  With
  **-R**,
  follow the symbolic links that are named as
  *file*.

- **-L**\
  With
  **-R**,
  follow all symbolic links to directories.

- **-P**\
  With
  **-R**,
  follow no symbolic links.

- **-x**\
  With
  **-R**,
  stay on the file system of each
  *file*.

The last one of
**-H**,
**-L**
and
**-P**
counts.
An argument of
**--**
ends the options.

## FILES

- **/etc/passwd**\
  The names, the numbers and the login groups of the users.

- **/etc/group**\
  The names and the numbers of the groups.

## EXIT STATUS

- **0**\
  All files were changed.

- **1**\
  An option, the
  *owner*
  or the
  *group*
  was wrong, no
  *file*
  was given, or a file could not be changed.

## DIAGNOSTICS

A wrong option or a missing operand gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call or what was wrong, and the name, for example

```
1	errno	al_env::fs::visit:fchown()	file
```

## EXAMPLES

Give a home directory to its user and the user's login group:

```
chown -R alice: /home/alice
```

Change only the group:

```
chown :staff report.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**chown**
follows POSIX.1-2024 (Issue 8).
With
**-R**
and none of
**-H**,
**-L**
and
**-P**,
which the standard leaves open, the links are not followed.
*owner*<b>:</b>
and
**-x**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**chown**
9\.7:

- The owners and the groups that are set and the exit status are the same.

- GNU
  **chown**
  also takes the old form
  *owner*<b>.</b>*group*
  and numbers with a
  **+**
  in front, and has
  **-c**,
  **-v**,
  **-f**,
  **--reference**,
  **--from**,
  **--preserve-root**,
  the long forms like
  **--recursive**,
  **--help**
  and
  **--version**,
  but no
  **-x**.

- The diagnostics have the form described above instead of the
  *chown: changing ownership of 'file': Operation not permitted*
  form of GNU.

## SEE ALSO

[**chgrp**(1)](chgrp.1.md),
[**chmod**(1)](chmod.1.md),
[**id**(1)](id.1.md),
**chown**(2),
**passwd**(5),
**group**(5)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**chown**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chown.html>
