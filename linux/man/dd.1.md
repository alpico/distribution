# DD(1)

## NAME

dd - copy a file in blocks

## SYNOPSIS

**dd**
\[*operand* ...\]

## DESCRIPTION

**dd**
copies the standard input to the standard output, or the files of
**if**
and
**of**,
in blocks of 512 bytes.
Each block is one read and one write, so that a short read gives a short
block.
At the end it writes on the standard error the whole and the partial blocks
that were read and written, and the bytes with the time and the speed:

```
2+1 records in
2+1 records out
1100 bytes copied, 0.000041 s, 26.8 MB/s
```

## OPERANDS

- <b>if=</b>*file*\
  Read the
  *file*
  instead of the standard input.

- <b>of=</b>*file*\
  Write the
  *file*
  instead of the standard output, which is made, and cut behind the part that
  is written unless
  **conv=notrunc**.

- <b>ibs=</b>*n*, <b>obs=</b>*n*\
  The bytes of a block that is read, and of one that is written; the blocks
  that are read are then collected into ones of
  **obs**
  bytes.

- <b>bs=</b>*n*\
  The bytes of both, where every block is written as it was read, unless a
  conversion of the data like
  **swab**
  or
  **block**
  is asked for; then the blocks are collected as with
  **ibs**
  and
  **obs**.

- <b>count=</b>*n*\
  Copy only
  *n*
  blocks of the input.

- <b>skip=</b>*n*\
  Skip
  *n*
  blocks of the input first, by seeking or reading.

- <b>seek=</b>*n*\
  Skip
  *n*
  blocks of the output first.

- <b>cbs=</b>*n*\
  The bytes of a record for
  **block**,
  **unblock**,
  **ascii**,
  **ebcdic**
  and
  **ibm**.

- <b>conv=</b>*list*\
  Conversions, apart by commas:

  - **notrunc**\
    Do not cut the output file.

  - **noerror**\
    Go on after an error of reading.

  - **sync**\
    Fill every short block that is read with zeros to the size of
    **ibs**,
    or with spaces for
    **block**
    and
    **unblock**.

  - **fsync**, **fdatasync**\
    Write the data, and with
    **fsync**
    the metadata as well, to the disk at the end.

  - **excl**, **nocreat**\
    Fail when the output file is there, or when it is not.

  - **swab**\
    Swap the bytes of each pair.
    A byte that is left at the end of a block makes a pair with the first one of
    the next block, and the last byte of the input stays as it is.

  - **lcase**, **ucase**\
    Make the capital letters of ASCII small ones, or the small ones capital.

  - **ascii**\
    Convert EBCDIC to ASCII, and with
    **cbs**
    also
    **unblock**.

  - **ebcdic**, **ibm**\
    Convert ASCII to EBCDIC, and with
    **cbs**
    also
    **block**.
    **ebcdic**
    takes the table of POSIX, whose inverse
    **ascii**
    takes;
    **ibm**
    differs from it in the five bytes of
    **^**,
    **\~**,
    and three above 127.

  - **block**\
    Make lines of any length into records of
    **cbs**
    bytes: the newline is dropped, a shorter line is filled with spaces, and a
    longer one is cut, which the report counts as
    *truncated records*.

  - **unblock**\
    Make records of
    **cbs**
    bytes into lines: the spaces at the end of a record are dropped and a newline
    is added.

  The conversions take effect in the order
  **swab**,
  **ascii**,
  **lcase**
  or
  **ucase**,
  **block**
  or
  **unblock**,
  and
  **ebcdic**
  or
  **ibm**
  at last.
  Without
  **cbs**,
  **block**
  and
  **unblock**
  have no effect.
  Two of
  **lcase** and **ucase**,
  of
  **block** and **unblock**,
  or of
  **ascii**,
  **ebcdic** and **ibm**
  conflict.

- <b>iflag=</b>*list*, <b>iflags=</b>*list*\
  **fullblock**
  reads until a block is full,
  **count_bytes**
  and
  **skip_bytes**
  take
  **count**
  and
  **skip**
  in bytes, and
  **direct**
  and
  **nonblock**
  open the input so.

- <b>oflag=</b>*list*\
  **append**
  appends to the output,
  **seek_bytes**
  takes
  **seek**
  in bytes, and
  **direct**,
  **sync**,
  **dsync**
  and
  **nonblock**
  open the output so.

- <b>status=</b>*level*\
  **none**
  writes no report,
  **noxfer**
  leaves out the line with the bytes, and
  **progress**
  is taken without an effect.

A number
*n*
can have a unit behind it:
**c**
for one byte,
**w**
for two,
**b**
for 512,
**k**
or
**K**
for 1024,
**m**
or
**M**
for 1024 squared, and so on with
**G**
and
**T**,
which count in powers of 1000 with a
**B**
behind them.
A product of numbers like
**2x512**
counts as their product.

## EXIT STATUS

- **0**\
  The input was copied.

- **1**\
  An operand was wrong, conversions conflicted, or a file could not be opened,
  read or written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
the place or what was wrong, and the operand, for example

```
0	errno	coreutils:invalid operand	bs=x
```

## EXAMPLES

Write an image to a USB stick, and make sure it is on it:

```
dd if=disk.img of=/dev/sdX bs=4M conv=fsync
```

Copy the first sector of a disk:

```
dd if=/dev/sda of=mbr.bin bs=512 count=1
```

Make a file of 100 MiB of zeros:

```
dd if=/dev/zero of=empty.img bs=1M count=100
```

Make the EBCDIC records of 80 bytes of a tape into lines of ASCII:

```
dd if=/dev/st0 of=cards.txt ibs=800 cbs=80 conv=ascii
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**dd**
follows POSIX.1-2024 (Issue 8), also its
**iflags=fullblock**.
Only the POSIX locale is supported, which the standard allows, so
**lcase**
and
**ucase**
change the letters of ASCII only.
The conversions
**fsync**,
**fdatasync**,
**excl**
and
**nocreat**,
the other flags of
**iflag**
and
**oflag**,
**status**,
the line with the bytes, and the units other than
**b**
and
**k**
are extensions.

### GNU Coreutils

Compared with GNU
**dd**
9\.7:

- The data and the records of the report are the same, also for the conversions
  of the data and the truncated records.

- GNU
  **dd**
  writes the line with the bytes as
  *1100 bytes (1.1 kB, 1.1 KiB) copied, 4.1e-05 s, 26.8 MB/s*
  and the speed in other units, warns when
  **skip**
  goes behind the end of the input, shows the progress with
  **status=progress**,
  and also has
  **conv=sparse**,
  the other flags of
  **iflag**
  and
  **oflag**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *dd: invalid number: 'x'*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md),
[**cp**(1)](cp.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**dd**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/dd.html>
