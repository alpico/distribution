# BASENC(1)

## NAME

basenc - encode or decode data in one of several encodings

## SYNOPSIS

**basenc**
*encoding*
\[**-di**\]
\[**-w** *columns*\]
\[*file*\]

## DESCRIPTION

**basenc**
writes the bytes of the
*file*,
or of the standard input without one or for a
*file*
of
**-**,
as text in the
*encoding*,
with lines of 76 characters, which is one of

- **--base64**\
  Base64 of RFC 4648, as
  [**base64**(1)](base64.1.md)
  writes it.

- **--base64url**\
  Base64 with
  **-**
  and
  **\_**
  for the names of files and URLs.

- **--base32**\
  Base32, as
  [**base32**(1)](base32.1.md)
  writes it.

- **--base32hex**\
  Base32 with the digits and the letters up to
  **V**.

- **--base16**\
  Two hex digits in upper case for every byte.

- **--base2msbf**\
  Eight bits for every byte, the most significant first.

- **--base2lsbf**\
  Eight bits for every byte, the least significant first.

- **--z85**\
  Z85 of ZeroMQ: five characters for every four bytes, so the input has to be
  a multiple of four bytes, or of five characters when decoding.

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
  An option was wrong, the
  *encoding*
  was missing, there was more than one
  *file*,
  the
  *file*
  could not be read, the input was not valid, or the output could not be
  written.

## DIAGNOSTICS

Input that cannot be encoded or decoded gives the line
*invalid input*.
A wrong option, a missing
*encoding*
or a second
*file*
gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

Make a token for a URL from random bytes:

```
head -c 24 /dev/urandom | basenc --base64url
```

Show the bits of a byte:

```
printf A | basenc --base2msbf
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**basenc**
utility.

### GNU Coreutils

Compared with GNU
**basenc**
9\.7:

- The output and the exit status are the same.

- For
  **--z85**
  input whose length is not a multiple of four, GNU
  **basenc**
  writes nothing of its last block of about 30 KB; here the whole groups in
  front of the rest are written.

- GNU also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *basenc: invalid input*
  form of GNU.

## SEE ALSO

[**base64**(1)](base64.1.md),
[**base32**(1)](base32.1.md),
[**od**(1)](od.1.md)
