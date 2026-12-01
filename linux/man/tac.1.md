# TAC(1)

## NAME

tac - write files with their lines in reverse order

## SYNOPSIS

**tac**
\[**-b**\]
\[**-s** *separator*\]
\[*file* ...\]

## DESCRIPTION

**tac**
writes every
*file*,
or the standard input without one or for
**-**,
with the last line first.
A line ends with a newline, and the last one of a file may have none; it
is written as it is, so that it runs into the line before.

A file is mapped, and other input is read into memory as a whole.

## OPTIONS

- **-s** *separator*\
  The lines end with the
  *separator*
  instead of a newline, which can have more than one byte, like
  **-s ---**.
  An empty
  *separator*
  is the zero byte.
  It can be written together with the option, like
  **-s,**.

- **-b**\
  The separator is in front of the lines instead of behind them.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were written.

- **1**\
  An option was wrong, a file could not be read, or the output could not be
  written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the option.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name, for example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

Show the newest entries of a log first:

```
tac /var/log/app.log | less
```

Reverse a list of zero-terminated names:

```
find . -print0 | tac -s ''
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**tac**
utility.

### GNU Coreutils

Compared with GNU
**tac**
9\.7:

- The output and the exit status are the same.

- GNU
  **tac**
  also has
  **-r**
  for a separator that is a regular expression, the long forms
  **--before**
  and
  **--separator**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *tac: failed to open 'missing' for reading: No such file or directory*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md),
**rev**(1),
[**tail**(1)](tail.1.md)
