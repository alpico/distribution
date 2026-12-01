# TR(1)

## NAME

tr - translate, delete or squeeze characters

## SYNOPSIS

**tr**
\[**-cCst**\]
*set1*
*set2*

**tr**
**-s**
\[**-cC**\]
*set1*

**tr**
**-d**
\[**-cC**\]
*set1*

**tr**
**-ds**
\[**-cC**\]
*set1*
*set2*

## DESCRIPTION

**tr**
copies the standard input to the standard output and translates each
character of
*set1*
into the one of
*set2*
at the same place, which is extended with its last character.
A character that is twice in
*set1*
takes the last one.
**-d**
deletes the characters of
*set1*,
and
**-s**
squeezes repeats of the characters of the last set into one.

A set has characters, the escapes
**\\\\**,
**\\a**,
**\\b**,
**\\f**,
**\\n**,
**\\r**,
**\\t**,
**\\v**
and
<b>\\</b>*ooo*
with octal digits, and:

- *c1*<b>-</b>*c2*\
  The characters from
  *c1*
  to
  *c2*.

- <b>\[:</b>*class*<b>:\]</b>\
  The characters of a class:
  **alnum**,
  **alpha**,
  **blank**,
  **cntrl**,
  **digit**,
  **graph**,
  **lower**,
  **print**,
  **punct**,
  **space**,
  **upper**
  or
  **xdigit**.
  In
  *set2*
  of a translation only
  **\[:upper:\]**
  and
  **\[:lower:\]**
  are taken, at the places of
  **\[:lower:\]**
  and
  **\[:upper:\]**
  in
  *set1*.

- <b>\[=</b>*c*<b>=\]</b>\
  The character
  *c*.

- <b>\[</b>*c*<b>\*</b>*n*<b>\]</b>\
  In
  *set2*,
  the character
  *c*
  *n*
  times, or as often as
  *set1*
  needs without
  *n*.

In a UTF-8 locale a character is the one of UTF-8, also when a set has the
escapes of its bytes like
**\\303\\244**,
and a byte of the input that is no UTF-8 stays as it is.
Otherwise each byte is a character of its own.
The classes have the characters of ASCII.

## OPTIONS

- **-c**, **-C**\
  Take the characters that are not in
  *set1*,
  in their order.

- **-d**\
  Delete the characters of
  *set1*.

- **-s**\
  Squeeze repeats of the characters of the last set into one.

- **-t**\
  Cut
  *set1*
  to the length of
  *set2*
  instead of extending
  *set2*.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **LC_ALL**, **LC_CTYPE**, **LANG**\
  The first one of them that is set and not empty is a UTF-8 locale if it has
  **UTF-8**
  or
  **utf8**
  in it, in any case.

## EXIT STATUS

- **0**\
  The input was copied.

- **1**\
  An option or a set was wrong, or the input could not be read or the output
  written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
and what was wrong, for example

```
0	errno	coreutils:range-endpoints are in reverse order
```

## EXAMPLES

Write a text in capitals:

```
tr '[:lower:]' '[:upper:]' < text
```

Put each word on a line of its own:

```
tr -cs '[:alnum:]' '\n' < text
```

Remove the carriage returns of a file from DOS:

```
tr -d '\r' < dos.txt > unix.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**tr**
follows POSIX.1-2024 (Issue 8).
Besides the POSIX locale it knows UTF-8 locales, where the classes have only
the characters of ASCII and the order of a range and of a complement is the
one of the code points.
**-C**
is the same as
**-c**,
as both orders are the ones of the code points, and
**-t**
is an extension.

### GNU Coreutils

Compared with GNU
**tr**
9\.7:

- In the POSIX locale the output and the exit status are the same.

- GNU
  **tr**
  works on bytes also in a UTF-8 locale, so that it breaks characters of more
  than one byte.

- GNU
  **tr**
  also has the long forms like
  **--delete**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *tr: range-endpoints of 'z-a' are in reverse collating sequence order*
  form of GNU.

## SEE ALSO

**sed**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**tr**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/tr.html>
