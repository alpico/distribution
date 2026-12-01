# PRINTENV(1)

## NAME

printenv - write the environment or the values of variables

## SYNOPSIS

**printenv**
\[**-0**\]
\[*name* ...\]

## DESCRIPTION

Without a
*name*,
**printenv**
writes every variable of its environment as
*name*<b>=</b>*value*
in a line.
Otherwise it writes the value of every
*name*
that is set, also an empty one.

## OPTIONS

- **-0**, **--null**\
  End the lines with a zero byte instead of a newline, so that values with
  newlines can be told apart.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All was written.

- **1**\
  A
  *name*
  was not set; a
  *name*
  with a
  **=**
  in it is never set.

- **2**\
  An option was wrong, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
An error of writing is written as one line of tab-separated fields: the
error number, the word
**errno**,
the place of the failed call, and the name.

## EXAMPLES

Check whether a variable is set, also to an empty value:

```
printenv EDITOR >/dev/null || EDITOR=vi
```

Look at the environment of a process:

```
tr '\0' '\n' < /proc/$pid/environ
printenv -0 | sort -z | tr '\0' '\n'
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**printenv**
utility;
[**env**(1)](env.1.md)
without an operand writes the environment.

### GNU Coreutils

Compared with GNU
**printenv**
9\.7:

- The output and the exit status are the same.

- GNU
  **printenv**
  also takes abbreviations like
  **--nul**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *printenv: invalid option -- 'x'*
  form of GNU.

## SEE ALSO

[**env**(1)](env.1.md),
**environ**(7)
