# RMDIR(1)

## NAME

rmdir - remove empty directories

## SYNOPSIS

**rmdir**
\[**-pv**\]
*dir  ...*

## DESCRIPTION

**rmdir**
removes each
*dir*,
which has to be empty, in the order given.
A directory has to come before the one that contains it.

A
*dir*
that cannot be removed is reported, and
**rmdir**
goes on with the next one.

## OPTIONS

- **-p**\
  Remove the directories in the name of each
  *dir*
  as well: after
  **a/b/c**,
  **a/b**
  and then
  **a**.
  This goes on as long as the name has more than one component, so that
  **rmdir -p ./a/b**
  also tries to remove
  **.**
  and fails.
  A directory in the name that is not empty stops it with an error.

- **-v**\
  Write each name before it is removed.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All directories were removed.

- **1**\
  An option was wrong, or a directory could not be removed.

## DIAGNOSTICS

Errors are written to the standard error as one line of tab-separated fields:
the error number, the word
**errno**,
the place of the failed call, and the name of the directory, for example

```
39	errno	rmdir:unlinkat()	a
```

for a directory that is not empty.

## EXAMPLES

Remove a directory and the ones it is in:

```
rmdir -p build/out/obj
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**rmdir**
follows POSIX.1-2024 (Issue 8).
**-v**
is an extension.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**rmdir**
9\.7:

- The directories that are removed and the exit status are the same, also for
  names with slashes in a row and for
  **./**.

- GNU
  **rmdir**
  also has
  **--ignore-fail-on-non-empty**,
  the long forms
  **--parents**
  and
  **--verbose**,
  **--help**
  and
  **--version**,
  and writes the names of
  **-v**
  in the form
  *rmdir: removing directory, 'a'*.

- The diagnostics have the form described above instead of the
  *rmdir: failed to remove 'a': message*
  form of GNU.

## SEE ALSO

[**mkdir**(1)](mkdir.1.md),
[**rm**(1)](rm.1.md),
**rmdir**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**rmdir**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rmdir.html>
