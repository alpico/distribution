# ECHO(1)

## NAME

echo - write arguments to standard output

## SYNOPSIS

**echo**
\[**-neE**\]
\[*string* ...\]

## DESCRIPTION

**echo**
writes its
*string*
operands to the standard output, separated by single spaces and followed by a
newline.
Without operands, only the newline is written.

By default the strings are written as they are, backslashes included.
With
**-e**,
the escape sequences described below are replaced by the characters they
stand for.

Most shells, among them
**sh**(1)
of linux.pico, have
**echo**
built in, and a command
**echo**
in a script runs the built-in one, which can differ; see
**COMPATIBILITY**.
This page describes the program, which runs when it is called by its path or
from a program that is not a shell.

## OPTIONS

Arguments at the start that consist of a
**-**
and one or more of the letters
**n**,
**e**
and
**E**
are options.
The first argument that is not such an option, and every argument after it, is
a string to be written, even when it begins with
**-**.
An argument of
**--**
is a string as well, and does not end the options.

- **-n**\
  Do not write the newline at the end.

- **-e**\
  Replace the escape sequences in the strings.

- **-E**\
  Write backslashes as they are.
  This is the default; the last of
  **-e**
  and
  **-E**
  counts.

## ESCAPE SEQUENCES

With
**-e**,
these sequences are recognized in any of the strings:

- **\\\\**\
  backslash

- **\\a**\
  alert (BEL)

- **\\b**\
  backspace

- **\\c**\
  write nothing more: neither the rest of the strings nor the newline

- **\\e**\
  escape (ESC)

- **\\f**\
  form feed

- **\\n**\
  newline

- **\\r**\
  carriage return

- **\\t**\
  horizontal tab

- **\\v**\
  vertical tab

- **\\0**<i>num</i>\
  the byte with the octal value of the zero to three digits of
  *num*

- **\\x**<i>hh</i>\
  the byte with the hexadecimal value of the one or two digits of
  *hh*

- **\\u**<i>hhhh</i>\
  the character with the hexadecimal Unicode value of the one to eight digits of
  *hhhh*,
  in UTF-8

A backslash in front of any other character, or at the end of a string, is
written as it is.

## EXIT STATUS

- **0**\
  The strings were written.

- **1**\
  The output could not be written.

## DIAGNOSTICS

An output that cannot be written is reported on the standard error as one line
of tab-separated fields: the error number, the word
**errno**,
the place of the failed call and an empty name, for example

```
28	errno	echo:write()
```

for a full disk.

## EXAMPLES

Write a line:

```
echo Hello, world
```

Write a prompt without a newline:

```
echo -n "Name: "
```

Write two lines with a tab in the second one:

```
echo -e "first\nsecond\tcolumn"
```

Write a string that could be taken for options, portably:

```
printf "%s\n" "$string"
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 (Issue 8) leaves it to the implementation what happens when the
first operand consists of a
**-**
and the letters
**n**,
**e**
and
**E**,
or when an operand contains a backslash.
This version uses that freedom for the options and the escape sequences
described above.
It does not take the XSI option of the standard, which asks for the escape
sequences without
**-e**
and for
**-n**
to be written as a string.

The standard does not support
**--**
as the end of the options, and neither does this version.

Only the POSIX locale is supported, which the standard allows:
**LANG**,
**LC_ALL**,
**LC_CTYPE**,
**LC_MESSAGES**
and
**NLSPATH**
have no effect.

POSIX recommends
[**printf**(1)](printf.1.md)
for new scripts, as
**echo**
cannot write a string that begins with
**-n**
or contains a backslash in the same way on all systems.

### The built-in echo of sh

The
**echo**
built into
**sh**(1)
of linux.pico follows the XSI option instead: it replaces the escape sequences
without an option, and writes
**-e**
as a string.
**echo -e 'a\\tb'**
therefore writes
**-e**
and a tab in the shell, and only a tab with the program.

### GNU Coreutils

Compared with GNU
**echo**
9\.7:

- The options and the escape sequences are the same, including several options
  at the start and the extensions
  **\\e**,
  **\\x**
  and
  **\\u**.

- GNU
  **echo**
  also reads an octal value without the leading zero, as in
  **\\101**;
  this version writes such a sequence as it is.

- GNU
  **echo**
  writes its help and its version for a single argument of
  **--help**
  or
  **--version**;
  this version writes these arguments as strings.

- GNU
  **echo**
  ignores the options and replaces the escape sequences when
  **POSIXLY_CORRECT**
  is set; this version does not look at the environment.

- Both report an output that cannot be written and exit with the status 1, GNU
  **echo**
  with a message of the form
  *echo: write error: message*.

## SEE ALSO

[**printf**(1)](printf.1.md),
**sh**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**echo**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/echo.html>
