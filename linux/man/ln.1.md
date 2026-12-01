# LN(1)

## NAME

ln - make links to files

## SYNOPSIS

**ln**
\[**-fsv**\]
\[**-L**|**-P**\]
*source*
*target*

**ln**
\[**-fsv**\]
\[**-L**|**-P**\]
*source*
...
*dir*

**ln**
\[**-fsv**\]
\[**-L**|**-P**\]
*source*

## DESCRIPTION

**ln**
makes a hard link, or with
**-s**
a symbolic link, to each
*source*.
If the last operand is a directory, the links go into it with the last part
of the name of each
*source*;
otherwise there are two operands, and the link is the
*target*.
With a single operand the link goes into the current directory.

A symbolic link holds the
*source*
as it is given, which does not need to exist.
A hard link to a symbolic link is one to the link itself, unless
**-L**;
directories get no hard links.
A link that is there already is an error, unless
**-f**.
An error with one
*source*
is told, and the others are linked anyway.

## OPTIONS

- **-f**\
  Remove a link that is there first.
  A hard link to the same directory entry, a
  *source*
  that is not there and a directory are refused before that.

- **-L**\
  Make a hard link to what a symbolic link
  *source*
  points to.

- **-P**\
  Make a hard link to a symbolic link
  *source*
  itself; this is the default.

- **-s**\
  Make symbolic links;
  **-L**
  and
  **-P**
  do not count then.

- **-v**\
  Write
  *'link' => 'source'*
  for each hard link and
  *'link' -> 'source'*
  for each symbolic link.

The last one of
**-L**
and
**-P**
counts.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All links were made.

- **1**\
  An option was wrong, operands were missing, a link could not be made, a hard link with
  **-f**
  would replace the
  *source*
  itself or has no
  *source*,
  or more than two operands were given and the last one is no directory.

## DIAGNOSTICS

A wrong option or missing operands give the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the names, for example

```
17	errno	ln:linkat()	a	b
```

for a link that is there.

## EXAMPLES

Make a symbolic link to a version of a library:

```
ln -s libfoo.so.1.2 libfoo.so
```

Replace a link that is there:

```
ln -sf /opt/app-2.0 /opt/app
```

Make hard links to some files in a directory:

```
ln a.txt b.txt backup/
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**ln**
follows POSIX.1-2024 (Issue 8).
Of the choices the standard leaves to the implementation,
**-P**
is the default and directories get no hard links; a directory is refused
before the target is removed with
**-f**.
The single operand and
**-v**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**ln**
9\.7:

- The links that are made are the same.

- GNU
  **ln**
  exits with 1 for all errors.

- GNU
  **ln**
  also has
  **-b**
  and
  **-S**
  for backups,
  **-i**
  to ask,
  **-n**
  and
  **-T**
  for a target that is a link to a directory,
  **-r**
  for relative symbolic links,
  **-t**
  for the directory, the long forms like
  **--symbolic**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *ln: failed to create hard link 'b': File exists*
  form of GNU.

## SEE ALSO

[**link**(1)](link.1.md),
[**readlink**(1)](readlink.1.md),
**link**(2),
**symlink**(2),
**symlink**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**ln**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ln.html>
