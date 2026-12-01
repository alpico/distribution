# OD(1)

## NAME

od - dump files in octal and other formats

## SYNOPSIS

**od**
\[**-abcdfilosvx**\]
\[**-A** *radix*\]
\[**-j** *skip*\]
\[**-N** *count*\]
\[**-S** *bytes*\]
\[**-t**
*type*\] ...
\[**-w**\[*bytes*\]\]
\[**--endian=big**|**little**\]
\[*file* ...\]

**od**
\[**-bcdosx**\]
\[*file*\]
\[\[**+**\]*offset*\[**.**\]\[**b**\]\]

## DESCRIPTION

**od**
writes the bytes of the
*file*s,
which are read as one input, or of the standard input without one or for
**-**.
Each line has the offset of its first byte in octal and then 16 bytes in the
types of
**-t**,
a line for each type, where the first type is octal units of two bytes
without one.
A line that is the same as the one before is written as a single
**\***
for all of its repeats, and the offset behind the end comes last.

In the second form, without
**-A**,
**-j**,
**-N**,
**-t**
and
**-v**,
the last of at most two operands is an
*offset*
when it starts with a
**+**,
or when it is the second one and starts with a digit.
It is octal, decimal with a
**.**
behind it, or hexadecimal behind
**0x**,
and with a
**b**
behind it counts blocks of 512 bytes.
An operand that is no offset is a file.

## OPTIONS

- **-t** *type*\
  Write the bytes as the
  *type*,
  or as several types that follow each other in it:

  - **a**\
    The named characters of ASCII like
    **nul**
    and
    **sp**,
    without the high bit.

  - **c**\
    The characters, with escapes like
    **\\n**
    and
    **\\0**
    and the other bytes in three octal digits.

  - **d**, **o**, **u**, **x**\
    Signed decimal, octal, unsigned decimal and hexadecimal integers.
    A size behind the letter gives their bytes: 1, 2, 4 or 8, or
    **C**,
    **S**,
    **I**
    and
    **L**
    for those of the types
    *char*,
    *short*,
    *int*
    and
    *long*
    of C; 4 without one.

  - **f**\
    Floating point numbers of 2, 4, 8 or 16 bytes, or of the sizes of
    **F**
    (*float*),
    **D**
    (*double*),
    **L**
    (*long double*),
    **H**
    (half) and
    **B**
    (bfloat16); 8 without one.

  A
  **z**
  behind a type writes the printable characters of the line behind it, between
  **>**
  and
  **\<**.

- **-a**, **-b**, **-c**, **-d**, **-f**, **-i**, **-l**, **-o**, **-s**, **-x**\
  Short for
  **-t a**,
  **-t o1**,
  **-t c**,
  **-t u2**,
  **-t fF**,
  **-t dI**,
  **-t dL**,
  **-t o2**,
  **-t d2**
  and
  **-t x2**.

- **-A** *radix*\
  Write the offsets in decimal
  (**d**),
  octal
  (**o**),
  hexadecimal
  (**x**),
  or not at all
  (**n**).

- **-j** *skip*\
  Start behind the first
  *skip*
  bytes of the input.

- **-N** *count*\
  Write at most
  *count*
  bytes.

- **-v**\
  Write the lines that are repeats as well.

- **-w**\[\
  *bytes*\]
  Write
  *bytes*
  on each line, or 32 without a number.

- **-S** *bytes*\
  Write only the strings of at least
  *bytes*
  printable characters that a zero byte ends, each with its offset.

- **--endian=big**|**little**\
  Read the units of more bytes with this order of bytes.

The numbers of
**-j**,
**-N**,
**-S**
and
**-w**
are decimal, octal with a
**0**
in front, or hexadecimal behind
**0x**.
A unit behind them multiplies:
**b**
by 512,
**k**
or
**K**
by 1024,
**m**
or
**M**
by 1024 squared, and so on with
**G**,
**T**,
**P**
and
**E**,
which give powers of 1000 with a
**B**
behind them, like
**KB**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were written.

- **1**\
  An option was wrong, a file could not be read, the input was shorter than
  the bytes to skip, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the name or the value, for example

```
0	errno	coreutils:invalid type string	d16
```

## EXAMPLES

Look at the bytes of a file with their characters:

```
od -A x -t x1z data.bin
```

Show the end of the lines of a text:

```
od -c notes.txt
```

Read four integers of 32 bits from the offset 0x40:

```
od -A d -j 0x40 -N 16 -t d4 data.bin
```

The same offset in the older form, in decimal:

```
od -d data.bin +64.
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**od**
follows POSIX.1-2024 (Issue 8), also its second form with an offset operand.
The suffix
**z**
of a type, the sizes 2 and 16 and
**H**
and
**B**
of
**f**,
the units other than
**b**,
**k**
and
**m**
of
**-j**,
the units of
**-N**,
the hexadecimal offset operand,
**-a**,
**-f**,
**-i**,
**-l**,
**-S**,
**-w**
and
**--endian**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**od**
9\.7:

- The output and the exit status are the same.

- GNU
  **od**
  does not take a decimal offset operand with a
  **.**,
  and does not report an offset operand behind the end of an empty standard
  input.

- GNU
  **od**
  also has
  **--traditional**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *od: invalid type string 'd16'*
  form of GNU.

## SEE ALSO

**hexdump**(1),
**xxd**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**od**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/od.html>
