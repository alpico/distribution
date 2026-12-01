# ENV(1)

## NAME

env - run a command in a changed environment, or write the environment

## SYNOPSIS

**env**
\[**-0i**\]
\[**-u** *name*\]
\[*name*=*value* ...\]
\[*utility*
\[*argument* ...\]\]

## DESCRIPTION

**env**
takes the environment it got, changes it as the options and the
*name*<b>=</b>*value*
operands say, and runs
*utility*
with its
*arguments*
in it.
Without a
*utility*
it writes the changed environment instead, one
*name*<b>=</b>*value*
pair per line.

An operand with a
**=**
in it sets that variable.
A variable that is there already gets the new value in its place; new ones
come in front of the others.
The first operand that has no
**=**
is the
*utility*.

The
*utility*
is looked for in the
**PATH**
of the new environment, so that
**PATH=**
as an operand counts, and in the
**PATH**
that
**env**
got if the new environment has none.

## OPTIONS

- **-i**\
  Start from an empty environment instead of the one
  **env**
  got.
  A first operand of
  **-**
  does the same.

- **-u** *name*\
  Remove the variable
  *name*
  from the environment.

- **-0**\
  End each line of the written environment with a NUL byte instead of a
  newline.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **PATH**\
  Where the
  *utility*
  is looked for, unless the new environment has a
  **PATH**
  of its own.

## EXIT STATUS

- **0**\
  The environment was written.

- **1**\
  An option was wrong, or the environment could not be written.

- **126**\
  The
  *utility*
  was found but could not be run.

- **127**\
  The
  *utility*
  was not found.

Otherwise the exit status of the
*utility*.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
and the place of the failed call, for example

```
2	errno	env:execve()
```

for a
*utility*
that was not found.

## EXAMPLES

Run a command with a variable set:

```
env LC_ALL=C sort file
```

Run a command with nothing but a search path in its environment:

```
env -i PATH=/usr/bin:/bin sh -c 'echo $PATH'
```

Find a program by its name, as in the first line of a script:

```
#!/usr/bin/env python3
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**env**
follows POSIX.1-2024 (Issue 8).
The standard leaves a first operand of
**-**
unspecified; here it is the same as
**-i**.
**-u**
and
**-0**
are extensions.
A
*utility*
is looked for like
**execvp**(3)
does it: an empty part of
**PATH**
is the current directory, and a file that the system cannot run as a program
runs with
**sh**(1).
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**env**
9\.7:

- New variables come in front of the environment, the last operand first;
  GNU
  **env**
  puts them at its end in their order.

- GNU
  **env**
  refuses
  **-0**
  together with a
  *utility*;
  this version ignores it then.

- GNU
  **env**
  exits with 125 for its own errors, this version with 1.

- GNU
  **env**
  also has
  **-C**
  to change the directory,
  **-S**
  to split a string into arguments,
  **-a**
  for the name of the program, the options that block, ignore or reset
  signals,
  **-v**,
  the long forms like
  **--ignore-environment**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *env: 'x': No such file or directory*
  form of GNU.

## SEE ALSO

[**nice**(1)](nice.1.md),
[**printenv**(1)](printenv.1.md),
**sh**(1),
**execvp**(3),
**environ**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**env**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/env.html>
