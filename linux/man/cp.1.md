# CP(1)

## NAME

cp - copy files and directories

## SYNOPSIS

**cp**
\[**-abdfHilLnPpRrsTuvx**\]
\[**-S** *suffix*\]
\[**-t** *directory*\]
*source*
*target*

**cp**
\[*option* ...\]
*source*
\[*source* ...\]
*directory*

## DESCRIPTION

**cp**
copies the
*source*
to the
*target*,
or every
*source*
into the
*directory*
under its last name, when the last operand is a directory or with
**-t**.

A file that is there already is written over, keeping its mode and owner;
a new file gets the mode of the
*source*
without the bits of the
**umask**.
A directory is only copied with
**-R**,
with everything in it.
A file is not copied onto itself, and a directory not into itself.

## OPTIONS

- **-R**, **-r**\
  Copy directories with what is in them.
  Symbolic links in them are copied as links, and FIFOs and devices are made
  anew.

- **-H**\
  Follow the symbolic links that are operands.

- **-L**\
  Follow all symbolic links.

- **-P**\
  Follow no symbolic links, which is the default with
  **-R**.

- **-p**\
  Keep the mode, the owner and the group, and the times of access and change.

- **--preserve**<i>\[=</i>**list**<i>\]</i>\
  Keep what the
  *list*
  names:
  **mode**,
  **ownership**,
  **timestamps**,
  **links**
  for the hard links between the files, and
  **all**.

- <b>--no-preserve=</b>*list*\
  Do not keep these.

- **-a**\
  Like
  **-RP --preserve=all**.

- **-d**\
  Copy symbolic links as links, and keep hard links.

- **-f**\
  Remove a target that cannot be opened, and try again.

- **--remove-destination**\
  Remove every target first.

- **-i**\
  Ask on the standard error before a file is written over, and copy it only
  with an answer that starts with
  **y**
  or
  **Y**.

- **-n**\
  Write no file over.

- **-u**, **--update**\[\
  <b>=</b>*which*\]
  Write a file over only when it is older than its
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
  Keep a file that is written over by renaming it:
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

- **-l**\
  Make hard links instead of copies.

- **-s**\
  Make symbolic links instead of copies.

- **-t** *directory*\
  Copy into the
  *directory*.

- **-T**\
  Take the last operand as the target, also when it is a directory.

- **--parents**\
  Copy the whole name of every
  *source*
  into the
  *directory*,
  making the directories in it.

- **-x**\
  Stay on the file system of every
  *source*.

- **-v**\
  Write a line for every copy.

- **--reflink**\[\
  **=never**|**auto**|**always**\]
  Share the blocks of the data with the
  *source*
  where the file system can, which is
  **auto**
  without the option.

- **--attributes-only**, **--strip-trailing-slashes**\
  Copy no data, or leave the slashes at the end of a
  *source*
  out.

- **-Z**, **--context**, **--copy-contents**, <b>--sparse=</b>*when*\
  Taken for GNU
  **cp**,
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
  All files were copied, or left as they were by an answer of
  **-i**,
  by
  **-n**
  or by
  **-u**.

- **1**\
  An option was wrong, or a file could not be copied.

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

Copy a tree with everything kept:

```
cp -a project project.bak
```

Copy some files into a directory, and ask before one is written over:

```
cp -i *.conf /etc/app/
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**cp**
follows POSIX.1-2024 (Issue 8).
All options but
**-f**,
**-H**,
**-i**,
**-L**,
**-P**,
**-p**
and
**-R**
are extensions.

### GNU Coreutils

Compared with GNU
**cp**
9\.7:

- The copies, the output and the exit status are the same, with two
  exceptions.

- GNU
  **cp**
  exits with 1 when an answer of
  **-i**
  leaves a file as it is, while POSIX counts that as no error.

- Asked to copy a directory into itself, both fail, but GNU
  **cp**
  copies nothing into the new directory.

- GNU
  **cp**
  also keeps the extended attributes and the security context, and has
  **--keep-directory-symlink**,
  **--debug**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *cp: cannot stat 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

[**install**(1)](install.1.md),
[**ln**(1)](ln.1.md),
[**mv**(1)](mv.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**cp**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cp.html>
