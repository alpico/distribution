# SUM(1)

## NAME

sum - write 16-bit checksums and block counts of files

## SYNOPSIS

**sum**
\[**-rs**\]
\[*file* ...\]

## DESCRIPTION

**sum**
writes a line for every
*file*,
or for the standard input without one: a 16-bit checksum, the number of
blocks, and the name if there are operands.
A
*file*
of
**-**
is the standard input.

The default is the BSD checksum, which rotates the sum by one bit for every
byte, written as five digits, with blocks of 1024 bytes padded to five:

```
36979     1 notes.txt
```

The checksum of System V adds the bytes and folds the sum to 16 bits, and
counts blocks of 512 bytes:

```
542 1 notes.txt
```

## OPTIONS

- **-r**\
  The BSD checksum, the default.

- **-s**, **--sysv**\
  The checksum of System V.

Of
**-r**
and
**-s**
the last one counts.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The checksums of all files were written.

- **1**\
  An option was wrong, a
  *file*
  could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name, for example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

Compare a file with the checksum of an old System V system:

```
sum -s archive.tar
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**sum**
utility; its
[**cksum**(1)](cksum.1.md)
has a CRC instead.

### GNU Coreutils

Compared with GNU
**sum**
9\.7:

- The output and the exit status are the same.

- GNU
  **sum**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *sum: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**cksum**(1)](cksum.1.md),
[**md5sum**(1)](md5sum.1.md)
