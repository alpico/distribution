# INSTALL(1)

## NAME

install - copy files and set their attributes

## SYNOPSIS

**install**
\[**-bCDpsTv**\]
\[**-g** *group*\]
\[**-m** *mode*\]
\[**-o** *owner*\]
\[**-S** *suffix*\]
*source dest*

**install**
\[**-bCDpsv**\]
\[**-g** *group*\]
\[**-m** *mode*\]
\[**-o** *owner*\]
\[**-S** *suffix*\]
*source*
\[*source* ...\]
*directory*

**install**
\[**-bCDpsv**\]
\[**-g** *group*\]
\[**-m** *mode*\]
\[**-o** *owner*\]
\[**-S** *suffix*\]
**-t**
*directory*
*source*
\[*source* ...\]

**install**
**-d**
\[**-v**\]
\[**-g** *group*\]
\[**-m** *mode*\]
\[**-o** *owner*\]
*directory*
\[*directory* ...\]

## DESCRIPTION

**install**
copies the
*source*
to
*dest*,
or every
*source*
into the
*directory*,
which is the last operand if it is one.
A file that is there already is removed first, so that a program that runs
from it is not changed.
The copies get the mode 0755, or the one of
**-m**,
and the owner and the group of
**-o**
and
**-g**.

## OPTIONS

- **-d**\
  Make the operands as directories, with the ones in front of them, and give
  the operands the attributes, also if they are there already.

- **-D**\
  Make the directories in front of
  *dest*
  first, or the
  *directory*
  of
  **-t**.

- **-m** *mode*\
  The mode, in octal or symbolic like
  [**chmod**(1)](chmod.1.md)
  takes it.

- **-o** *owner*, **-g** *group*\
  The owner and the group, as name or number.

- **-p**\
  Give the copies the times of the last access and the last change of the
  content of the sources.

- **-C**\
  Do not copy a source if
  *dest*
  has its content already, and the mode, owner and group that it would get.

- **-s**\
  Strip the symbols of the copies with
  **strip**(1),
  or the program of
  **--strip-program**.

- <b>--strip-program=</b>*program*\
  The program that strips.

- **-b**, **--backup**\[\
  <b>=</b>*control*\]
  Keep a file that is replaced by renaming it, like
  [**cp**(1)](cp.1.md)
  does.

- **-S** *suffix*\
  The suffix of a backup, which is
  **\~**
  without it.

- **-t** *directory*\
  Copy into the
  *directory*.

- **-T**\
  Take
  *dest*
  as a file, also if it is a directory.

- **-v**\
  Tell every directory that is made and every file that is copied, like

```
install: creating directory 'x'
's' -> 'x/z' (backup: 'x/z~')
```

- **-c**, **-Z**\
  Taken without an effect.

The options have the long forms of GNU as well, like
**--mode**
for
**-m**.
An argument of
**--**
ends the options.

## ENVIRONMENT

- **VERSION_CONTROL**\
  The way of the backups of
  **-b**
  without a
  *control*.

- **SIMPLE_BACKUP_SUFFIX**\
  The suffix of the backups without
  **-S**.

## EXIT STATUS

- **0**\
  All files were copied or all directories made.

- **1**\
  An option or an operand was wrong, or a file could not be copied, made,
  stripped or given its attributes.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	coreutils:cannot stat	missing
```

## EXAMPLES

Install a program that root owns:

```
install -o root -g root -m 755 build/tool /usr/local/bin/
```

Install a configuration into a directory that may not be there yet:

```
install -D -m 644 app.conf /etc/app/app.conf
```

Make directories for a package:

```
install -d -m 755 pkg/usr/bin pkg/usr/share/man/man1
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**install**
utility.

### GNU Coreutils

Compared with GNU
**install**
9\.7:

- The files, their attributes, the backups, the messages of
  **-v**
  and the exit status are the same.

- GNU
  **install**
  sets SELinux contexts with
  **-Z**
  and
  **--context**,
  which have no effect here, and also has
  **--debug**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *install: cannot stat 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

[**cp**(1)](cp.1.md),
[**chmod**(1)](chmod.1.md),
[**chown**(1)](chown.1.md),
**strip**(1)
