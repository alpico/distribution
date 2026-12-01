# MV(1)

## NAME

mv - move or rename files

## SYNOPSIS

**mv**
\[**-bfinTuv**\]
\[**-S** *suffix*\]
\[**-t** *directory*\]
*source*
*target*

**mv**
\[*option* ...\]
*source*
\[*source* ...\]
*directory*

## DESCRIPTION

**mv**
renames the
*source*
to the
*target*,
or moves every
*source*
into the
*directory*
under its last name, when the last operand is a directory or with
**-t**.

A file that is there already is replaced, and so is an empty directory by a
directory.
A file on another file system is copied with its mode, owner, times and hard
links, and removed then.
A directory is not moved into itself.

## OPTIONS

- **-f**\
  Ask nothing, and replace the targets.

- **-i**\
  Ask on the standard error before a file is replaced, and move it only with an
  answer that starts with
  **y**
  or
  **Y**.

- **-n**\
  Replace no file.

- **-u**, **--update**\[\
  <b>=</b>*which*\]
  Replace a file only when it is older than its
  *source*,
  or for
  *which*
  **all**
  always,
  **older**
  so, and
  **none**
  or
  **none-fail**
  never.

- **-b**, **--backup**\[\
  <b>=</b>*control*\]
  Keep a file that is replaced by renaming it:
  **simple**
  or
  **never**
  puts the suffix behind it,
  **numbered**
  or
  **t**
  a number like
  **.\~1\~**,
  and
  **existing**
  or
  **nil**,
  the default, a number when there is a numbered one already.
  **none**
  or
  **off**
  keeps none.

- **-S** *suffix*\
  The suffix of a backup, which is
  **\~**
  without it.

- **-t** *directory*\
  Move into the
  *directory*.

- **-T**\
  Take the last operand as the target, also when it is a directory.

- **--no-copy**\
  Do not copy a file to another file system, but fail.

- **--strip-trailing-slashes**\
  Leave the slashes at the end of a
  *source*
  out.

- **-v**\
  Write a line for every move.

- **-Z**, **--context**\
  Taken for GNU
  **mv**,
  without an effect.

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
  All files were moved, or left where they were by an answer of
  **-i**,
  by
  **-n**
  or by
  **-u**.

- **1**\
  An option was wrong, or a file could not be moved.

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

Rename a file:

```
mv draft.txt final.txt
```

Move the logs into an archive, keeping the ones there as backups:

```
mv -b -t archive/ *.log
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**mv**
follows POSIX.1-2024 (Issue 8).
All options but
**-f**
and
**-i**
are extensions.

### GNU Coreutils

Compared with GNU
**mv**
9\.7:

- The files, the output and the exit status are the same, also across file
  systems, but for one exception.

- GNU
  **mv**
  exits with 1 when an answer of
  **-i**
  leaves a file as it is, while POSIX counts that as no error.

- GNU
  **mv**
  also keeps the extended attributes and the security context, and has
  **--exchange**,
  **--debug**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *mv: cannot stat 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

[**cp**(1)](cp.1.md),
**rename**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**mv**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mv.html>
