# TAIL(1)

## NAME

tail - write the end of files

## SYNOPSIS

**tail**
\[**-fqv**\]
\[**-c**
\[**+**\]*number*|**-n**
\[**+**\]*number*\]
\[*file* ...\]

## DESCRIPTION

**tail**
writes the last 10 lines of each
*file*,
or of the standard input without one or for
**-**.
With more than one
*file*
each one gets a line
**==>** *file* **\<==**
in front, and an empty line between them.

A file with a size is mapped, so that only its end is read; others are read
as a whole.

## OPTIONS

- **-n** *number*\
  Write the last
  *number*
  lines, or from the line
  *number*
  on with a
  **+**
  in front, counted from 1.

- **-c** *number*\
  The same with bytes.

- **-f**\
  After the end, keep writing what is appended to the files.
  They are read again when the system tells that one of them was written, and
  once in a while, as not every file system tells.
  A pipe is not followed, as nothing comes behind its end.

- **-q**\
  Write no lines with the names.

- **-v**\
  Write the lines with the names also for a single
  *file*.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were written.

- **1**\
  An option or a
  *number*
  was wrong, a file could not be read, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the name or the value, for example

```
0	errno	coreutils:lines	invalid number	x
```

## EXAMPLES

Look at the last lines of a log:

```
tail -n 50 /var/log/messages
```

Watch a log grow:

```
tail -f build.log
```

Leave out the first line of a table:

```
tail -n +2 table.csv
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**tail**
follows POSIX.1-2024 (Issue 8).
More than one
*file*,
**-q**
and
**-v**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**tail**
9\.7:

- The output and the exit status are the same, also for
  **-f**.

- GNU
  **tail**
  also takes the old forms
  <b>-</b>*number*
  and
  <b>+</b>*number*,
  suffixes like
  **k**
  on the numbers, and has
  **-F**,
  **-z**,
  **--pid**,
  **-s**,
  **--retry**,
  the long forms like
  **--lines**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *tail: invalid number of lines: 'x'*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md),
[**head**(1)](head.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**tail**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/tail.html>
