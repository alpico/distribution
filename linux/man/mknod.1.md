# MKNOD(1)

## NAME

mknod - make special files

## SYNOPSIS

**mknod**
\[**-m** *mode*\]
*name*
**b**|**c**|**u**
*major minor*

**mknod**
\[**-m** *mode*\]
*name*
**p**

## DESCRIPTION

**mknod**
makes the special file
*name*:
a block device with
**b**,
a character device with
**c**
or
**u**,
both with their
*major*
and
*minor*
number, or a FIFO with
**p**,
which takes no numbers.
The numbers are decimal, or octal with a
**0**
or hex with a
**0x**
in front.

The file gets the mode 0666 without the bits of the umask.
Devices can only be made by root.

## OPTIONS

- **-m** *mode*\
  The mode of the file, in octal or symbolic from
  **a=rw**
  on like
  [**chmod**(1)](chmod.1.md)
  takes it, which the umask does not change.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The file was made.

- **1**\
  An option, the type or the numbers were wrong, or the file could not be
  made.

## DIAGNOSTICS

A wrong option, type or number gives the line
*invalid argument*
with the usage and the argument that was wrong.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name, for example

```
1	errno	coreutils:mknod()	null
```

## EXAMPLES

Make the null device in a new root:

```
mknod -m 666 root/dev/null c 1 3
```

Make a FIFO that only its owner can use:

```
mknod -m 600 pipe p
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**mknod**
utility.

### GNU Coreutils

Compared with GNU
**mknod**
9\.7:

- The files, their modes and the exit status are the same.

- GNU
  **mknod**
  also has
  **-Z**
  and
  **--context**
  for SELinux, the long form
  **--mode**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *mknod: missing operand after 'q'*
  form of GNU, which adds a line about the numbers.

## SEE ALSO

[**mkfifo**(1)](mkfifo.1.md),
**mknod**(2)
