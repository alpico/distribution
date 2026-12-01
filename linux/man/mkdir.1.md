# MKDIR(1)

## NAME

mkdir - make directories

## SYNOPSIS

**mkdir**
\[**-pv**\]
\[**-m** *mode*\]
*dir  ...*

## DESCRIPTION

**mkdir**
makes each
*dir*,
in the order given.
A new directory gets the mode
**rwxrwxrwx**
without the bits of the umask, or the one of
**-m**.

A
*dir*
that cannot be made is reported, and
**mkdir**
goes on with the next one.

## OPTIONS

- **-m** *mode*\
  Give the new directories this
  *mode*,
  whatever the umask is.
  It is an octal number, like
  **755**,
  or the symbolic changes of
  [**chmod**(1)](chmod.1.md)
  to the mode
  **a=rwx**,
  like
  **g-w**
  or
  **u=rwx,go=rx**.
  Without
  **u**,
  **g**,
  **o**
  or
  **a**
  in front, the changes leave out the bits of the umask.

- **-p**\
  Make the missing directories in front of each
  *dir*
  as well, and take a
  *dir*
  that is a directory already as made.
  A file of another kind in its place is an error.
  The directories in front get the mode without the umask as well, and in any
  case the bits for the owner to write and search in them, so that the next one
  can be made in them.

- **-v**\
  Write
  *mkdir: created directory 'dir'*
  for each directory that is made.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All directories were made, or were there with
  **-p**.

- **1**\
  An option or a mode was wrong, a
  *dir*
  was missing, or a directory could not be made.

## DIAGNOSTICS

A wrong option or a missing operand gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the directory, for example

```
17	errno	mkdir:mkdirat()	a
```

for a directory that is there.

## EXAMPLES

Make a directory and the ones it is in:

```
mkdir -p src/net/http
```

Make a directory that only the owner can use, whatever the umask:

```
mkdir -m 700 private
```

Make a directory that the group cannot write to:

```
mkdir -m g-w shared
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**mkdir**
follows POSIX.1-2024 (Issue 8).
The directory of
**-m**
is made with the mode and the umask, and then gets the mode, so that it is
never less restricted than the mode, as the standard asks.
**-v**
is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**mkdir**
9\.7:

- The directories that are made, their modes and the exit status are the same,
  also with the umasks 000, 077, 0222, 0377 and 0700.

- GNU
  **mkdir**
  also has
  **-Z**
  and
  **--context**
  for SELinux, the long forms like
  **--parents**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *mkdir: cannot create directory 'a': message*
  form of GNU.

## SEE ALSO

[**chmod**(1)](chmod.1.md),
[**rmdir**(1)](rmdir.1.md),
**mkdir**(2),
**umask**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**mkdir**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkdir.html>
