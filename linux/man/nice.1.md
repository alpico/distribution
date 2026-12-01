# NICE(1)

## NAME

nice - run a command with a different nice value

## SYNOPSIS

**nice**
\[**-n** *increment*\]
*utility*
\[*argument* ...\]

**nice**

## DESCRIPTION

**nice**
adds an
*increment*
to its own nice value and runs
*utility*
with its
*arguments*
with the new value.
A higher nice value gives the process less of the processors.
The values go from -20 to 19; the system takes a value outside of them as the
end that is nearer.

Without the right to change the nice value that way, like when it is lowered
without privileges,
**nice**
writes a warning and runs the
*utility*
anyway with the value as it is.

The
*utility*
is looked for in
**PATH**.
Without a
*utility*
**nice**
writes its nice value.

## OPTIONS

- **-n** *increment*\
  Add this decimal number, which may have a
  **+**
  or a
  **-**
  in front, instead of 10.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **PATH**\
  Where the
  *utility*
  is looked for.

## EXIT STATUS

- **0**\
  The nice value was written.

- **1**\
  An option was wrong, or the nice value could not be read.

- **125**\
  The
  *increment*
  was no number.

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
Other errors and the warning are written as one line of tab-separated
fields: the error number, the word
**errno**,
and the place of the failed call, for example

```
13	errno	nice:setpriority()
```

when the value could not be lowered.

## EXAMPLES

Build with less of the processors:

```
nice make
```

Run a backup with the lowest share:

```
nice -n 19 tar cf /backup/home.tar /home
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**nice**
follows POSIX.1-2024 (Issue 8).
The
*increment*
without
**-n**
is 10, which the standard leaves to the implementation.
Writing the nice value without a
*utility*
is an extension.
A
*utility*
is looked for like
**execvp**(3)
does it.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**nice**
9\.7:

- The nice values and the exit statuses are the same, and both warn when the
  value cannot change.

- GNU
  **nice**
  also takes the old form
  <b>-</b>*increment*
  and has the long form
  **--adjustment**,
  **--help**
  and
  **--version**.

- GNU
  **nice**
  exits with 125 for a wrong option, this version with 1.

- The diagnostics have the form described above instead of the
  *nice: cannot set niceness: Permission denied*
  form of GNU.

## SEE ALSO

**renice**(1),
**setpriority**(2),
**execvp**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**nice**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/nice.html>
