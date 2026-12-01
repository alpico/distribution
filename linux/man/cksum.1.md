# CKSUM(1)

## NAME

cksum - write the checksums and sizes of files

## SYNOPSIS

**cksum**
\[**-a** *algorithm*\]
\[*file* ...\]

## DESCRIPTION

**cksum**
writes the CRC of POSIX and the size in bytes of each
*file*,
or of the standard input without one or for
**-**,
as

```
checksum size name
```

where the name and its space are left out without a
*file*.

## OPTIONS

- **-a** *algorithm*\
  Take another algorithm:
  **crc**,
  the default;
  **bsd**
  and
  **sysv**,
  whose lines have the sum and the size in blocks; or the digests
  **md5**,
  **sha1**,
  **sha224**,
  **sha256**,
  **sha384**,
  **sha512**,
  **blake2b**
  and
  **sm3**,
  which are written as

```
MD5 (name) = digest
```

with the name of the digest and
**-**
for the standard input.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were checked.

- **1**\
  An option was wrong, a file could not be read, or the output could not be
  written.

## DIAGNOSTICS

A wrong option or algorithm gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name, for example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

Check that a copy is the same:

```
cksum original.tar copy.tar
```

Write the SHA-256 digest of a file:

```
cksum -a sha256 release.tar
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**cksum**
follows POSIX.1-2024 (Issue 8).
**-a**
is an extension.

### GNU Coreutils

Compared with GNU
**cksum**
9\.7:

- The output and the exit status are the same for all algorithms.

- GNU
  **cksum**
  also has
  **-c**
  to check the digests of a list,
  **-l**,
  **--untagged**,
  **--base64**,
  **--raw**,
  **-z**,
  the algorithm
  **crc32b**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *cksum: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**md5sum**(1)](md5sum.1.md),
[**sha256sum**(1)](sha256sum.1.md),
[**sum**(1)](sum.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**cksum**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cksum.html>
