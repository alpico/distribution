# MD5SUM(1)

## NAME

md5sum, md4sum, sha1sum, sha224sum, sha256sum, sha384sum, sha512sum, sha3sum,
b2sum - write the hashes of files

## SYNOPSIS

**md5sum**
\[**-btz**\]
\[**--tag**\]
\[*file* ...\]

**sha3sum**
\[**-btz**\]
\[**-a** *bits*\]
\[**--tag**\]
\[*file* ...\]

**b2sum**
\[**-btz**\]
\[**-l** *bits*\]
\[**--tag**\]
\[*file* ...\]

## DESCRIPTION

These tools write a line with the hash of every
*file*,
or of the standard input without one or for a
*file*
of
**-**:
the hash in hex, two spaces and the name.
**md5sum**
takes MD5,
**md4sum**
MD4,
**sha1sum**
SHA-1,
**sha224sum**,
**sha256sum**,
**sha384sum**
and
**sha512sum**
the SHA-2 hashes of these lengths,
**sha3sum**
SHA3-224 or the SHA-3 hash of
**-a**,
and
**b2sum**
BLAKE2b.

A name with a backslash or a newline is written with
**\\\\**
and
**\\n**,
and the line starts with a backslash.

## OPTIONS

- **-b**, **--binary**\
  Write a
  **\***
  in front of the name instead of the second space, which marks the
  binary mode.
  Linux reads all files in the same way.

- **-t**, **--text**\
  Write two spaces in front of the name, the default.

- **--tag**\
  Write the BSD form, like

```
MD5 (notes.txt) = b1946ac92492d2347c6235b4d2611184
```

- **-z**, **--zero**\
  End the lines with a zero byte instead of a newline, and do not escape the
  names.

- **-l** *bits*, <b>--length=</b>*bits*\
  Only for
  **b2sum**:
  the length of the hash, a multiple of 8 up to 512, which is also the length
  of 0.

- **-a** *bits*\
  Only for
  **sha3sum**:
  the length of the hash, 224, 256, 384 or 512, and 0 for 224.
  **-l**
  is the same.
  With
  **--tag**
  the name of the hash has the length, like
  **SHA3-256**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The hashes of all files were written.

- **1**\
  An option was wrong, a
  *file*
  could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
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

Write the hash of a download to compare it with the published one:

```
sha256sum image.iso
```

A short BLAKE2b hash of every file in a directory:

```
b2sum -l 128 *
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has none of these utilities.

### GNU Coreutils

Compared with GNU Coreutils 9.7:

- The output and the exit status are the same.

- GNU checks the hashes of a list with
  **-c**,
  also with
  **--ignore-missing**,
  **--quiet**,
  **--status**,
  **--strict**
  and
  **-w**,
  which are not here.

- GNU also has
  **--help**
  and
  **--version**.

- GNU has no
  **sha3sum**.
  The one of busybox checks a list with
  **-c**,
  also with
  **-s**
  and
  **-w**,
  and has neither
  **-b**,
  **-t**,
  **-z**
  nor
  **--tag**.

- The diagnostics have the form described above instead of the
  *md5sum: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**cksum**(1)](cksum.1.md),
[**sum**(1)](sum.1.md)
