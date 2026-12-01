# SEQ(1)

## NAME

seq - write a sequence of numbers

## SYNOPSIS

**seq**
\[**-w**\]
\[**-s** *separator*\]
\[*first*
\[*increment*\]\]
*last*

## DESCRIPTION

**seq**
writes the numbers from
*first*,
1 without it, up to
*last*
in steps of
*increment*,
1 without it, or down with a negative
*increment*,
each in a line.

The numbers are decimals like
**-1.25**
with up to 18 digits.
They are added up exactly, without floating point, and written with as
many digits behind the point as
*first*
and
*increment*
have.

## OPTIONS

- **-w**, **--equal-width**\
  Pad the numbers with zeros in front to the same width.

- **-s** *separator*, <b>--separator=</b>*separator*\
  Put the
  *separator*
  between the numbers instead of a newline; the last one still ends with a
  newline.
  It can be written together with the option, like
  **-s,**.

An argument of
**--**
ends the options, and a negative number is taken as one.

## EXIT STATUS

- **0**\
  The numbers were written.

- **1**\
  An option or a number was wrong, the increment was 0, or the output could not
  be written.

## DIAGNOSTICS

A wrong option or number gives a line with
*invalid argument*
and the usage.
An error of writing is one line of tab-separated fields: the error number,
the word
**errno**,
and the place of the failed call.

## EXAMPLES

Count down:

```
seq 10 -1 1
```

Name files with numbers of the same width:

```
for n in $(seq -w 1 12); do touch "part$n"; done
```

Write a list of prices apart by commas:

```
seq -s, 0.5 0.25 2
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**seq**
utility.

### GNU Coreutils

Compared with GNU
**seq**
9\.7:

- The output and the exit status are the same for the decimal numbers that both
  take.

- GNU
  **seq**
  also takes numbers with an exponent like
  **1e3**,
  in hexadecimal like
  **0x10**,
  **inf**,
  integers beyond 18 digits, a format of
  **printf**
  with
  **-f**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *seq: invalid floating point argument: 'x'*
  form of GNU.

## SEE ALSO

[**printf**(1)](printf.1.md),
[**shuf**(1)](shuf.1.md)
