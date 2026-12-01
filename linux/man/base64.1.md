# BASE64(1)

## NAME

base64, base32 - encode or decode data as text

## SYNOPSIS

**base64**
\[**-di**\]
\[**-w** *columns*\]
\[*file*\]

**base32**
\[**-di**\]
\[**-w** *columns*\]
\[*file*\]

## DESCRIPTION

**base64**
writes the bytes of the
*file*,
or of the standard input without one or for a
*file*
of
**-**,
as the text of Base64 of RFC 4648, with lines of 76 characters.
**base32**
writes Base32 instead.
The end of the text is padded with
**=**
to a whole group of four or eight characters.

## OPTIONS

- **-d**, **--decode**\
  Decode the text back to the bytes.
  Newlines are left out; another byte that is not in the alphabet is an
  error.

- **-i**, **--ignore-garbage**\
  Leave out all bytes that are not in the alphabet when decoding.

- **-w** *columns*, <b>--wrap=</b>*columns*\
  Break the lines after so many characters, or not at all with 0.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All was encoded or decoded.

- **1**\
  An option was wrong, there was more than one
  *file*,
  the
  *file*
  could not be read, the input of
  **-d**
  was not valid, or the output could not be written.

## DIAGNOSTICS

Input that cannot be decoded gives the line
*invalid input*.
A wrong option or a second
*file*
gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
0	errno	coreutils:invalid wrap size	x
```

## EXAMPLES

Put a binary file into a mail or a JSON string:

```
base64 -w 0 key.der
```

Decode a secret that is pasted in:

```
base64 -d > key.der
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has neither
**base64**
nor
**base32**;
its
**uuencode**(1)
has a mode of Base64.

### GNU Coreutils

Compared with GNU
**base64**
and
**base32**
9\.7:

- The output and the exit status are the same.

- GNU also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *base64: invalid input*
  form of GNU.

## SEE ALSO

[**basenc**(1)](basenc.1.md),
**uuencode**(1)
