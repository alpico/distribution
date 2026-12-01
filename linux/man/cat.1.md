# CAT(1)

## NAME

cat - concatenate and print files

## SYNOPSIS

**cat**
\[**-u**\]
\[*file* ...\]

## DESCRIPTION

**cat**
reads the
*file*
operands in sequence and writes their contents to the standard output in the
same sequence.
Without operands, it reads the standard input.
An operand of
**-**
stands for the standard input at that place in the sequence; it can be given
more than once, and each occurrence reads on from where the previous one
stopped.

The bytes are copied unchanged.
Each block that is read is written before the next one is read, and where the
system allows it the data is moved by
**splice**(2)
without passing through
**cat**
at all.
The output is therefore never held back, with or without
**-u**.

A file that cannot be opened or read is reported, and
**cat**
goes on with the next operand.

## OPTIONS

The options come before the operands, and an argument of
**--**
ends them.
An argument after the first operand is an operand, even when it begins with
**-**.

- **-u**\
  Write the bytes of each file without delay as they are read.
  This is what
  **cat**
  does anyway, so the option is accepted and has no further effect.

## OPERANDS

- *file*\
  A pathname of an input file of any type that can be read, or
  **-**
  for the standard input.
  A directory cannot be read and is reported as an error.

## EXIT STATUS

- **0**\
  All input files were written successfully.

- **1**\
  An option was not known, a file could not be opened or read, or the output
  could not be written.

## DIAGNOSTICS

Errors are written to the standard error as one line of tab-separated fields:
the error number, the word
**errno**,
the place of the failed call, and the name of the file, for example

```
2	errno	coreutils:open()	missing
```

An error that does not come from the system has the number 0, like the usage
line for an option that is not known.

## EXAMPLES

Join two files into a third one:

```
cat part1 part2 > whole
```

Put a header and a footer around the standard input:

```
generate | cat header - footer > report
```

Append to a file without losing its contents:

```
cat more >> doc
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**cat**
follows POSIX.1-2024 (Issue 8).

Only the POSIX locale is supported, which the standard allows:
**LANG**,
**LC_ALL**,
**LC_CTYPE**,
**LC_MESSAGES**
and
**NLSPATH**
have no effect, as the bytes are copied without interpretation and the
diagnostics are not translated.

The standard allows, but does not require,
**cat**
to treat an output that is the same regular file as an input as an error.
This version does not detect it; see
**BUGS**.

### GNU Coreutils

Compared with GNU
**cat**
9\.7:

- None of the options of GNU
  **cat**
  but
  **-u**
  is available:
  **-A**,
  **-b**,
  **-e**,
  **-E**,
  **-n**,
  **-s**,
  **-t**,
  **-T**,
  **-v**
  and their long forms, and neither
  **--help**
  nor
  **--version**.
  They give the usage line and the status 1.
  POSIX recommends
  **sed -n l**
  in place of
  **-v**,
  **-e**
  and
  **-t**,
  and
  **pr -n**
  or
  **nl**
  in place of
  **-n**.

- GNU
  **cat**
  takes options behind the operands as well, so that
  **cat file -u**
  reads one file.
  This version takes
  **-u**
  there for the name of a file, as the Utility Syntax Guidelines of POSIX
  describe.

- GNU
  **cat**
  refuses to read a regular file that is also its output, with the message
  *input file is output file*.
  This version reads such a file until it is stopped or the disk is full.

- The diagnostics have the tab-separated form described under
  **DIAGNOSTICS**
  instead of the
  *cat: name: message*
  form of GNU, and are not translated.

## BUGS

**cat file >> file**
does not end: the data that is appended is read again.
Use a temporary file, or
**cat file > tmp && cat tmp >> file**
to double a file.

## SEE ALSO

[**head**(1)](head.1.md),
**more**(1),
[**nl**(1)](nl.1.md),
[**pr**(1)](pr.1.md),
**sed**(1),
[**tail**(1)](tail.1.md),
[**tee**(1)](tee.1.md),
**splice**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**cat**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cat.html>
