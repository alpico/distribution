# RM(1)

## NAME

rm - remove files and directories

## SYNOPSIS

**rm**
\[**-diRrv**\]
*file*
...

**rm**
**-f**
\[**-diRrv**\]
\[*file* ...\]

## DESCRIPTION

**rm**
removes each
*file*.
A symbolic link is removed itself, not what it points to.
A directory is only removed with
**-r**
or
**-R**,
together with everything in it, or with
**-d**
when it is empty.

A
*file*
whose last part is
**.**
or
**..**,
or that is the root directory by any name, is never removed; it gets a
message.
An error with one
*file*
is told, and the others are removed anyway.

Without
**-f**,
when the standard input is a terminal,
**rm**
asks before it removes a file that cannot be written, or goes into such a
directory.
With
**-i**
it asks before each file, before it goes into a directory and before it
removes the directory.
A question is written to the standard error and answered with a line on the
standard input; a line that starts with
**y**
or
**Y**
is a yes.
A file that is not removed keeps the directories it is in.

## OPTIONS

- **-d**\
  Remove empty directories.

- **-f**\
  Ask nothing, and take files that are not there and no operands as no error.

- **-i**\
  Ask before each file.

- **-R**, **-r**\
  Remove directories with everything in them.

- **-v**\
  Write
  *removed 'file'*
  or
  *removed directory 'dir'*
  for each file and directory that was removed.

The last one of
**-f**
and
**-i**
counts.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were removed, apart from the ones that were answered with no.

- **1**\
  An option was wrong, a
  *file*
  was missing without
  **-f**,
  a file or directory could not be removed or stays because something in it
  stays, a
  *file*
  was refused, or the output of
  **-v**
  could not be written.

## DIAGNOSTICS

A wrong option or a missing operand gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call, and the name of the file, for example

```
21	errno	al_env::fs::visit:unlink()	dir
```

for a directory without
**-r**.
A refused
*file*
gives the place
*rm:refused*.

## EXAMPLES

Remove a directory tree:

```
rm -r build
```

Remove files that may not be there, without a question:

```
rm -f *.o core
```

Remove a file whose name starts with a dash:

```
rm -- -file
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**rm**
follows POSIX.1-2024 (Issue 8).
A directory that stays because something in it was answered with no or could
not be removed is an error, as only the files that were answered with no are
left out of the exit status; such a directory is not asked for.
The questions and the messages of
**-v**
have the form described above, which the standard leaves open.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**rm**
9\.7:

- The files that are removed, the output of
  **-v**
  and the exit status are the same, also for
  **.**,
  **..**
  and the root, apart from the next point.

- GNU
  **rm**
  exits with 0 when a directory stays because a directory in it was answered
  with no, and asks for a directory that cannot be removed as a file in it was
  answered with no.

- The questions of GNU
  **rm**
  name the kind of the file, like
  *remove write-protected regular file 'f'?*.

- GNU
  **rm**
  also has
  **-I**
  and
  **--interactive**
  for fewer or more questions,
  **--one-file-system**,
  **--no-preserve-root**
  to remove the root,
  **--preserve-root=all**,
  the long forms like
  **--recursive**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *rm: cannot remove 'dir': Is a directory*
  form of GNU.

## SEE ALSO

[**rmdir**(1)](rmdir.1.md),
[**unlink**(1)](unlink.1.md),
**unlink**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**rm**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rm.html>
