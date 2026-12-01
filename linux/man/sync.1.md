# SYNC(1)

## NAME

sync - write the caches of files to the disks

## SYNOPSIS

**sync**

**sync**
\[**-d**|**-f**\]
*file*
\[*file* ...\]

## DESCRIPTION

Without a
*file*,
**sync**
writes all data in the caches of the system to the disks.
Otherwise it writes the data and the attributes of every
*file*
and waits until they are on the disk.

## OPTIONS

- **-d**, **--data**\
  Only the data of the files and what is needed to read it back, not the
  times.

- **-f**, **--file-system**\
  The whole file systems that hold the files.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All was written.

- **1**\
  An option was wrong,
  **-d**
  had no
  *file*
  or came with
  **-f**,
  or a
  *file*
  could not be opened or written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
22	errno	coreutils:sync()	/dev/null
```

## EXAMPLES

Make sure that an image is on a USB stick before it is pulled:

```
cp image.iso /media/stick/ && sync -f /media/stick/image.iso
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**sync**
utility.

### GNU Coreutils

Compared with GNU
**sync**
9\.7:

- The exit status is the same.

- GNU
  **sync**
  also takes abbreviations like
  **--dat**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *sync: error syncing '/dev/null': Invalid argument*
  form of GNU.

## SEE ALSO

**sync**(2),
**fsync**(2),
**syncfs**(2)
