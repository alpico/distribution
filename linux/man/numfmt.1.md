# NUMFMT(1)

## NAME

numfmt - convert numbers to and from units like K, M or Gi

## SYNOPSIS

**numfmt**
\[*option* ...\]
\[*number* ...\]

## DESCRIPTION

**numfmt**
writes every
*number*
in a line, converted from the unit of
**--from**
to the one of
**--to**;
without a
*number*
it converts the fields of the lines of the standard input and copies the
rest of a line as it is.
The units are

- **none**\
  plain numbers, the default;

- **si**\
  **K**,
  **M**,
  **G**,
  **T**,
  **P**,
  **E**,
  **Z**,
  **Y**,
  **R**,
  **Q**
  for powers of 1000;

- **iec**\
  the same letters for powers of 1024;

- **iec-i**\
  powers of 1024 with an
  **i**
  behind the letter, like
  **Ki**;

- **auto**\
  for
  **--from**
  only: the letters of
  **si**
  or of
  **iec-i**.

A number with a unit is written with one digit behind the point below 10,
like
**1.5K**,
and rounded by
**--round**.
The numbers are exact fractions, so that for example
**0.15**
is never rounded as if it were a little less.

## OPTIONS

- <b>--from=</b>*unit*, <b>--to=</b>*unit*\
  The unit of the input and of the output.

- <b>--from-unit=</b>*n*, <b>--to-unit=</b>*n*\
  Multiply the input by
  *n*
  and divide the output by
  *n*.

- <b>--round=</b>*how*\
  Round
  **up**,
  **down**,
  **from-zero**,
  the default,
  **towards-zero**
  or to the
  **nearest**.

- <b>--suffix=</b>*text*\
  Write the
  *text*
  behind every number, and take it off the input.

- <b>--padding=</b>*n*\
  Pad the numbers to
  *n*
  columns on the left, or on the right for a negative
  *n*.
  Without it a field keeps the width of the blanks in front of it.

- <b>--format=</b>*format*\
  A format of
  [**printf**(1)](printf.1.md)
  with one
  **%f**
  and its flags
  **-**,
  **0**,
  **'**,
  a width and a precision, and text around it.

- **--grouping**\
  Group the digits as the locale does, which the POSIX locale does not.

- <b>--field=</b>*fields*\
  The fields of a line that are converted, the first by default, as a list of
  *n*,
  *n*-*m*,
  *n*-
  and
  \-*m*
  apart by commas.

- **-d** *char*, <b>--delimiter=</b>*char*\
  The fields are apart by the
  *char*
  instead of runs of blanks.

- **--header**\[=*n*\]\
  Copy the first line, or the first
  *n*
  lines, as they are.

- <b>--invalid=</b>*how*\
  What happens with what is not a number:
  **abort**
  ends with the status 2, the default,
  **fail**
  converts the rest and ends with 2,
  **warn**
  tells it and copies it, and
  **ignore**
  copies it.

- **-z**, **--zero-terminated**\
  The lines end with a zero byte.

- **--debug**\
  Taken without an effect.

The options take their value after a
**=**
or in the next argument, and may follow the operands.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All numbers were converted.

- **1**\
  An option was wrong, or the output could not be written.

- **2**\
  A number could not be converted.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the value, for example

```
0	errno	coreutils:invalid number	x
```

## EXAMPLES

Show the sizes of files for people:

```
ls -l | numfmt --header --field=5 --to=iec
```

Take a size like the ones of dd:

```
numfmt --from=iec 4G
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**numfmt**
utility.

### GNU Coreutils

Compared with GNU
**numfmt**
9\.7:

- The output and the exit status are the same.
  GNU
  **numfmt**
  computes in
  **long double**
  instead of exact fractions, so that it rounds a few numbers like
  **0.15**
  differently.

- GNU
  **numfmt**
  also has
  **--help**
  and
  **--version**,
  and its
  **--debug**
  tells about the input.

- The diagnostics have the form described above instead of the
  *numfmt: invalid number: 'x'*
  form of GNU.

## SEE ALSO

[**df**(1)](df.1.md),
[**du**(1)](du.1.md),
[**ls**(1)](ls.1.md)
