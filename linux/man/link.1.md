# LINK(1)

## NAME

link - make a hard link to a file

## SYNOPSIS

**link**
*file1*
*file2*

## DESCRIPTION

**link**
makes
*file2*
another name of the existing
*file1*,
with the system call
**link**(2).
*file2*
must not exist, and both have to be on the same file system.
A directory cannot be linked.

## OPTIONS

None.
A first argument of
**--**
is dropped.

## EXIT STATUS

- **0**\
  The link was made.

- **1**\
  There were not two operands, or the link could not be made.

## DIAGNOSTICS

Errors are written to the standard error as one line of tab-separated fields:
the error number, the word
**errno**,
the place of the failed call, and the names.

## EXAMPLES

```
link data data.backup
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**link**
follows POSIX.1-2024 (Issue 8), where it is part of the XSI option.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**link**
9\.7:

- The results and the exit status are the same.

- GNU
  **link**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *link: cannot create link 'b' to 'a': message*
  form of GNU.

## SEE ALSO

[**ln**(1)](ln.1.md),
[**unlink**(1)](unlink.1.md),
**link**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**link**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/link.html>
