# CHGRP(1)

## NAME

chgrp - change the group of files

## SYNOPSIS

**chgrp**
\[**-hx**\]
\[**-R**
\[**-H**|**-L**|**-P**\]\]
*group*
*file*
...

## DESCRIPTION

**chgrp**
gives each
*file*
the
*group*,
a name from
**/etc/group**
or a number.
A symbolic link is followed, and its target changes, unless
**-h**.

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

- **/etc/group**\
  The names and the numbers of the groups.

## EXIT STATUS

- **0**\
  All files were changed.

- **1**\
  An option or the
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
the place of the failed call, and the name, for example

```
1	errno	al_env::fs::visit:fchown()	file
```

## EXAMPLES

Let the group of the web server read a tree:

```
chgrp -R www-data /srv/site
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**chgrp**
follows POSIX.1-2024 (Issue 8).
With
**-R**
and none of
**-H**,
**-L**
and
**-P**,
which the standard leaves open, the links are not followed.
**-x**
is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**chgrp**
9\.7:

- The groups that are set and the exit status are the same.

- GNU
  **chgrp**
  takes a number with a
  **+**
  in front as a number, and also has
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
  *chgrp: changing group of 'file': Operation not permitted*
  form of GNU.

## SEE ALSO

[**chmod**(1)](chmod.1.md),
[**chown**(1)](chown.1.md),
[**id**(1)](id.1.md),
**chown**(2),
**group**(5)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**chgrp**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chgrp.html>
