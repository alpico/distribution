# DF(1)

## NAME

df - show the free space of file systems

## SYNOPSIS

**df**
\[**-ahHiklPtT**\]
\[**-B** *size*\]
\[<b>--type=</b>*type*<b>\] ...</b>
\[**-x**
*type*\] ...
\[**--output**\[=*list*\]\]
\[**--total**\]
\[*file* ...\]

## DESCRIPTION

**df**
writes a line for every mounted file system, or for the ones that the
*file*s
are on, with its source, its size, the space that is used and the one that is
available in blocks of 512 bytes, the part that is used in percent, rounded
up, and where it is mounted:

```
Filesystem     512B-blocks     Used Available Use% Mounted on
/dev/nvme0n1p2   975706112 41563136 884435432   5% /
```

File systems without blocks, the ones of autofs, and further mounts of a
device are left out.

## OPTIONS

- **-P**\
  Write the format of POSIX, with the header
  **512-blocks**
  and
  **Capacity**,
  and a line for every file system.

- **-k**\
  Count in blocks of 1024 bytes.

- **-B** *size*\
  Count in blocks of the
  *size*,
  which can have a unit like
  **K**
  or
  **MB**.

- **-h**, **-H**\
  Write the sizes short, like
  **12G**,
  in powers of 1024 or of 1000.

- **-i**\
  Show the inodes instead of the blocks.

- **-t**\
  Show the total space, which is shown anyway.

- **-T**\
  Show the type of every file system.

- **-a**\
  Show all file systems.

- **-l**\
  Leave out the remote file systems.

- <b>--type=</b>*type*\
  Show only the file systems of the
  *type*.

- **-x** *type*\
  Leave out the file systems of the
  *type*.

- **--output**\[=*list*\]\
  Show the columns of the
  *list*,
  or all of them:
  **source**,
  **fstype**,
  **itotal**,
  **iused**,
  **iavail**,
  **ipcent**,
  **size**,
  **used**,
  **avail**,
  **pcent**,
  **file**
  and
  **target**.

- **--total**\
  Add a line with the sums.

The options have the long forms of GNU as well, like
**--portability**
for
**-P**.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All was shown.

- **1**\
  An option was wrong, a
  *file*
  was not found, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name, for example

```
2	errno	coreutils:statx()	missing
```

## EXAMPLES

Show the space of the file system of the home directory in a short form:

```
df -h ~
```

Get the free KiB of the root file system in a script:

```
df -kP / | awk 'NR == 2 { print $4 }'
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**df**
follows POSIX.1-2024 (Issue 8).
All options but
**-k**,
**-P**
and
**-t**
are extensions.

### GNU Coreutils

Compared with GNU
**df**
9\.7:

- The output and the exit status are the same as the ones of GNU
  **df**
  with
  **POSIXLY_CORRECT**,
  which counts in blocks of 512 bytes; without it GNU
  **df**
  counts in blocks of 1024.

- GNU
  **df**
  takes
  **-t**
  for the types of
  **--type**.

- GNU
  **df**
  writes the header of
  **-B 1000**
  as
  **1kB-blocks**,
  refuses
  **-P**
  with
  **--output**,
  and also has
  **-m**,
  **--sync**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *df: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**du**(1)](du.1.md),
**mount**(8),
**statfs**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**df**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/df.html>
