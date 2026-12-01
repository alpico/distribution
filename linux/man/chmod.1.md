# CHMOD(1)

## NAME

chmod - change the mode of files

## SYNOPSIS

**chmod**
\[**-Rf**\]
*mode*
*file*
...

## DESCRIPTION

**chmod**
changes the permissions of each
*file*
as the
*mode*
says.
A symbolic link that is named is followed, and its target changes.
With
**-R**
the files in a directory change as well, all the way down; the symbolic links
found there are left alone.

A
*mode*
is an octal number like
**755**,
which sets the bits, or symbolic changes apart by commas.
A change is who, an operator and what:

- *who*\
  **u**
  for the owner,
  **g**
  for the group,
  **o**
  for the others and
  **a**
  for all of them, in any number.
  Without them all are changed, but not the bits of the umask.

- *operator*\
  **+**
  adds the bits,
  **-**
  takes them away and
  **=**
  sets them, which takes the others of
  *who*
  away.

- *what*\
  **r**
  read,
  **w**
  write,
  **x**
  execute or search,
  **X**
  execute for a directory or a file that someone can execute already,
  **s**
  set-user-ID or set-group-ID and
  **t**
  the sticky bit, in any number; or one of
  **u**,
  **g**
  and
  **o**
  for the bits that these have now.

A
*mode*
that starts with
**-**
like
**-w**
is a mode, not an option.

## OPTIONS

- **-R**\
  Change the files in directories as well.

- **-f**\
  Write no messages.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were changed.

- **1**\
  The
  *mode*
  was wrong, a
  *file*
  was missing, or a file could not be changed.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
the place of the failed call or what was wrong, and the name, for example

```
1	errno	coreutils:fchmodat()	/etc/passwd
```

## EXAMPLES

Make a script executable:

```
chmod +x build.sh
```

Let only the owner write in a tree, and let all search its directories:

```
chmod -R go-w,a+X project
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**chmod**
follows POSIX.1-2024 (Issue 8).
**-f**
is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**chmod**
9\.7:

- The modes that are set and the exit status are the same, also with the umasks
  022 and 077.

- GNU
  **chmod**
  exits with 1 when the umask keeps bits of a mode without
  *who*
  from changing, like
  **-r**
  with the umask 077; POSIX sets the bits the same way but sees no error.

- GNU
  **chmod**
  also has
  **-c**
  and
  **-v**
  to tell what changes,
  **--reference**,
  **--preserve-root**
  and the long forms like
  **--recursive**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *chmod: changing permissions of '/etc/passwd': Operation not permitted*
  form of GNU.

## SEE ALSO

[**chgrp**(1)](chgrp.1.md),
[**chown**(1)](chown.1.md),
[**ls**(1)](ls.1.md),
**umask**(1),
**chmod**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**chmod**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html>
