# TEE(1)

## NAME

tee - copy the standard input to the standard output and to files

## SYNOPSIS

**tee**
\[**-ai**\]
\[*file* ...\]

## DESCRIPTION

**tee**
copies the standard input to the standard output and to each
*file*,
which it creates or empties first.
Each block is written to all of them as soon as it is read; nothing is held
back.

A
*file*
of
**-**
is a file of that name, not the standard output.

A
*file*
that cannot be opened is reported and left out, and
**tee**
copies to the others.
An output that cannot be written is reported and left out as well, and the
copy to the others goes on.
Up to 255 files can be given; a further
*file*
is not created but reported, and the ones after it are left out as well.

## OPTIONS

- **-a**\
  Append to the files instead of emptying them.

- **-i**\
  Ignore the interrupt signal
  **SIGINT**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The input was copied to all outputs.

- **1**\
  An option was wrong, or there were more than 255 files.

- **2**\
  A file could not be opened.

- **3**\
  An output could not be written.

- **4**\
  The input could not be read.

## DIAGNOSTICS

Errors are written to the standard error as one line of tab-separated fields:
the error number, the word
**errno**,
the place of the failed call, and the name of the file.

## EXAMPLES

Look at the output of a build and keep it:

```
make 2>&1 | tee build.log
```

Add to a log that is kept across runs:

```
date | tee -a runs.log
```

Write to a file that needs other rights than the shell has:

```
echo 1 | sudo tee /proc/sys/vm/drop_caches
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**tee**
follows POSIX.1-2024 (Issue 8).
It writes without delay, treats
**-**
as a file name, and goes on after an error with the other outputs.
**-i**
blocks
**SIGINT**
instead of ignoring it, which has the same effect for
**tee**.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**tee**
9\.7:

- GNU
  **tee**
  exits with 1 for every error; this version tells them apart with the statuses
  2, 3 and 4.

- GNU
  **tee**
  has no limit on the number of files.

- GNU
  **tee**
  also has
  **-p**
  and
  **--output-error**
  for errors of pipes, the long forms
  **--append**
  and
  **--ignore-interrupts**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *tee: name: message*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**tee**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/tee.html>
