# PRINTF(1)

## NAME

printf - write arguments in a format

## SYNOPSIS

**printf**
*format*
\[*argument* ...\]

## DESCRIPTION

**printf**
writes the
*format*
with its escapes and conversions, where each conversion takes the next
*argument*.
The
*format*
is used again as long as arguments are left, and a conversion without one
takes an empty string or 0.
A first argument of
**--**
is dropped.

### Escapes

**\\\\**,
**\\a**,
**\\b**,
**\\f**,
**\\n**,
**\\r**,
**\\t**,
**\\v**,
<b>\\</b>*ooo*
with one to three octal digits,
**\\x**<i>HH</i>
with hexadecimal ones, and
**\\u**<i>HHHH</i>
and
**\\U**<i>HHHHHHHH</i>
for a character in UTF-8.

### Conversions

A conversion is
**%**
with optional flags
**-**,
**+**,
a space,
**#**
and
**0**,
a width, a precision after a dot, and its letter.
The width and the precision can be
**\***,
which takes them from the next argument, and
<b>%</b>*n*<b><span>\$</span></b>
takes the
*n*th
argument instead of the next one.

- **%d**, **%i**, **%o**, **%u**, **%x**, **%X**\
  An integer, in decimal, octal or hexadecimal.
  It can be written like in C, as
  **0x**<i>ff</i>
  or
  **0**<i>17</i>,
  or as
  <b>'</b>*c*
  for the code of the character
  *c*.

- **%f**, **%e**, **%g**, **%a**,\
  and their capitals
  A number with a fraction.

- **%c**\
  The first character of the argument.

- **%s**\
  The argument.

- **%b**\
  The argument with its escapes, where
  **\\0**<i>ooo</i>
  is an octal one and
  **\\c**
  ends the output.

- **%q**\
  The argument quoted for the shell.

- **%%**\
  A percent sign.

An argument that is not all a number for a conversion of a number is told,
the number that it starts with is taken, and the exit status is 1 at the end.

## EXIT STATUS

- **0**\
  All was written.

- **1**\
  An argument was no number, the
  *format*
  was wrong, or the output could not be written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
what was wrong, and the argument, for example

```
0	errno	coreutils:expected a numeric value	x
```

## EXAMPLES

Write a table:

```
printf '%-10s %5d\n' apples 3 pears 12
```

Write a number in hexadecimal with zeros in front:

```
printf '%04x\n' 255
```

Take the arguments in another order:

```
printf '%2$s %1$s\n' world hello
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**printf**
follows POSIX.1-2024 (Issue 8), also its
<b>%</b>*n*<b><span>\$</span></b>.
Only the POSIX locale is supported, which the standard allows.
**\\x**,
**\\u**,
**\\U**,
**%q**
and
**%a**
are extensions.

### GNU Coreutils

Compared with GNU
**printf**
9\.7:

- The output and the exit status are the same.

- GNU
  **printf**
  also has
  **--help**
  and
  **--version**
  as its only argument.

- The diagnostics have the form described above instead of the
  *printf: 'x': expected a numeric value*
  form of GNU.

## SEE ALSO

[**echo**(1)](echo.1.md),
**printf**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**printf**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/printf.html>
