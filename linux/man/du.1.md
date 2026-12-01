# DU(1)

## NAME

du - estimate the space that files use

## SYNOPSIS

**du**
\[**-a**|**-s**\]
\[**-0bikmlx**\]
\[**-H**|**-L**|**-P**\]
\[*file* ...\]

## DESCRIPTION

**du**
writes the space that every
*file*
uses, or the current directory without one, in blocks of 512 bytes, and the
space of every directory below it, each with its name behind a tab.
The space of a directory is the one of all that is in it.

A directory, and a file with more than one hard link, counts only the first
time it is seen, also under another
*file*,
so that a directory that was counted already is left out.

## OPTIONS

- **-a**\
  Write a line for every file as well, not only for the directories.

- **-s**\
  Write only a line for every
  *file*.

- **-k**\
  Count in blocks of 1024 bytes.

- **-m**\
  Count in blocks of 1024 times 1024 bytes.

- **-b**\
  Count the bytes of the files instead of their blocks.

- **-i**\
  Count the files instead.

- **-H**\
  Follow the symbolic links that are operands.

- **-L**\
  Follow all symbolic links, where every file counts once.

- **-P**\
  Follow no symbolic links, which is the default.

- **-l**\
  Count a file with several hard links for every one of them.

- **-x**\
  Stay on the file system of every
  *file*.

- **-0**\
  End every line with a zero byte instead of a newline.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were counted.

- **1**\
  An option was wrong, a file could not be read, or the output could not be
  written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name.

## EXAMPLES

Show the space of the directories in the home directory in KiB:

```
du -sk ~/* | sort -n
```

Find what takes the space of a tree, without other file systems:

```
du -kx /var | sort -n | tail
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**du**
follows POSIX.1-2024 (Issue 8).
**-0**,
**-b**,
**-i**,
**-l**,
**-m**
and
**-P**
are extensions.

### GNU Coreutils

Compared with GNU
**du**
9\.7:

- The output and the exit status are the same as the ones of GNU
  **du**
  with
  **POSIXLY_CORRECT**,
  which counts in blocks of 512 bytes; without it GNU
  **du**
  counts in blocks of 1024.

- GNU
  **du**
  also has
  **-c**,
  **-d**,
  **-h**,
  **-S**,
  **-B**,
  **-t**,
  **-X**,
  **--apparent-size**,
  **--inodes**,
  **--time**,
  the long forms like
  **--summarize**,
  **--help**
  and
  **--version**,
  and refuses
  **-a**
  with
  **-s**.

- The diagnostics have the form described above instead of the
  *du: cannot access 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

[**df**(1)](df.1.md),
[**ls**(1)](ls.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**du**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/du.html>
