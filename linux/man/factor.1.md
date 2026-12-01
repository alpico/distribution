# FACTOR(1)

## NAME

factor - write the prime factors of numbers

## SYNOPSIS

**factor**
\[**-h**\]
\[*number* ...\]

## DESCRIPTION

**factor**
writes every
*number*,
or every word of the standard input without one, with a colon behind it and
its prime factors from the smallest on:

```
360: 2 2 2 3 3 5
```

A number is a positive integer below 2^128, with blanks or a
**+**
in front.
The small factors are found by division and the others by the rho method of
Pollard, where a factor is prime by the test of Miller and Rabin, which is
certain below 2^81, and the strong test of Lucas above it.

## OPTIONS

- **-h**, **--exponents**\
  Write a factor that repeats once with its exponent, like
  **2^3**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All numbers were factored.

- **1**\
  An option or a number was wrong, the input could not be read, or the output
  could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the value, for example

```
0	errno	coreutils:is not a valid positive integer	x
```

## EXAMPLES

Factor a number with the exponents:

```
factor -h 1024
```

Find the primes below 30:

```
seq 2 30 | factor | awk 'NF == 2 { print $2 }'
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**factor**
utility.

### GNU Coreutils

Compared with GNU
**factor**
9\.7:

- The output and the exit status are the same up to 2^128.

- GNU
  **factor**
  also factors larger numbers, and has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *factor: 'x' is not a valid positive integer*
  form of GNU.

## SEE ALSO

[**seq**(1)](seq.1.md)
