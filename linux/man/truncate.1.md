# TRUNCATE(1)

## NAME

truncate - set the size of files

## SYNOPSIS

**truncate**
\[**-co**\]
**-s**
\[*+*|*-*|*\<*|*>*|*/*|*%*\]*size*
*file*
\[*file* ...\]

**truncate**
\[**-c**\]
**-r**
*reference*
\[**-s**
\[*+*|*-*\]*size*\]
*file*
\[*file* ...\]

## DESCRIPTION

**truncate**
sets the size of every
*file*,
which is made if it is not there.
What is cut off is lost, and what is added reads as zeros and needs no
blocks on most file systems.

The
*size*
is a number of bytes with an optional unit:
**K**
or
**KiB**
for 1024,
**KB**
for 1000, and so on with
**M**,
**G**
and
**T**;
**b**
for 512,
**w**
for 2 and
**c**
for 1.

## OPTIONS

- **-s** *size*\
  The new size.
  With a sign in front the file gets larger by
  **+**
  or smaller by
  **-**,
  with
  **\<**
  it gets at most and with
  **>**
  at least the
  *size*,
  and with
  **/**
  or
  **%**
  its size is rounded down or up to a multiple of it.

- **-r** *reference*\
  Take the size of the file
  *reference*,
  which
  **-s**
  with a sign makes larger or smaller.

- **-o**\
  Count the
  *size*
  in blocks for I/O of the file, as
  [**stat**(1)](stat.1.md)
  shows them with
  **%o**.

- **-c**\
  Do not make files.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files got their size.

- **1**\
  An option was wrong, or a
  *file*
  could not be made or get its size.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	truncate:open()	nodir/x
```

## EXAMPLES

Empty a log file that a program still writes:

```
truncate -s 0 app.log
```

Make an image of a disk of 4 GiB that takes no space yet:

```
truncate -s 4G disk.img
```

Round files up to a multiple of 4096 bytes:

```
truncate -s %4K *.bin
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**truncate**
utility.

### GNU Coreutils

Compared with GNU
**truncate**
9\.7:

- The sizes of the files and the exit status are the same.

- GNU
  **truncate**
  takes the units in lower case as well, and the larger ones up to
  **Q**,
  but not
  **b**,
  **w**
  and
  **c**.

- GNU
  **truncate**
  also has the long options
  **--size**,
  **--reference**,
  **--io-blocks**,
  **--no-create**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *truncate: cannot open 'nodir/x' for writing: No such file or directory*
  form of GNU.

## SEE ALSO

[**dd**(1)](dd.1.md),
**fallocate**(1),
**truncate**(2)
