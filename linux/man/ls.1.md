# LS(1)

## NAME

ls, dir, vdir - list directories and files

## SYNOPSIS

**ls**
\[**-ikqrs**\]
\[**-glno**\]
\[**-A**|**-a**\]
\[**-C**|**-m**|**-x**|**-1**\]
\[**-F**|**-p**\]
\[**-H**|**-L**\]
\[**-R**|**-d**\]
\[**-S**|**-f**|**-t**\]
\[**-c**|**-u**\]
\[**-bh**\]
\[*file* ...\]

## DESCRIPTION

**ls**
writes the names of the
*file*s
that are no directories, and then the names in every directory, or in the
current one without a
*file*.
With more than one
*file*
or with
**-R**
a directory starts with its name and a colon.

The names are sorted by their bytes, and the ones with a dot in front are left
out.
On a terminal they are written in columns down, as wide as the terminal or
**COLUMNS**,
with
**?**
for the characters that cannot be printed; otherwise one in a line as they are.

**dir**
is
**ls -C -b**
and
**vdir**
is
**ls -l -b**.

### Long format

With
**-l**
a line has the type and the mode, the links, the owner, the group, the size or
the major and minor numbers of a device, the time and the name, and the target
of a symbolic link behind
**->**:

```
-rw-r--r-- 1 alice staff 5000 Nov  4 09:06 notes.txt
lrwxrwxrwx 1 alice staff    5 Jan  2  2020 latest -> v1.2
```

The time is local, with the hour within the last half year and with the year
otherwise.
A line
**total** *blocks*
of the blocks of 512 bytes of all files comes first in a directory.

## OPTIONS

Of the options
**-C**,
**-m**,
**-x**
and
**-1**
and the ones of the long format, of
**-A**
and
**-a**,
**-F**
and
**-p**,
**-H**
and
**-L**,
**-S**,
**-f**
and
**-t**,
and of
**-c**
and
**-u**
the last one counts.

- **-a**\
  List all names, also
  **.**
  and
  **..**.

- **-A**\
  List all names but
  **.**
  and
  **..**.

- **-C**\
  Write the names in columns down.

- **-x**\
  Write the names in columns across.

- **-m**\
  Write the names apart by commas.

- **-1**\
  Write one name in a line, which leaves the long format as it is.

- **-l**\
  Write the long format.

- **-g**, **-o**\
  The long format without the owner, or without the group.

- **-n**\
  The long format with the numbers of the owner and the group.

- **-i**\
  Write the inode in front of a name.

- **-s**\
  Write the blocks of a file in front of its name, and the line
  **total**.

- **-k**\
  Count blocks of 1024 bytes.

- **-h**\
  Write sizes and blocks with a unit like
  **4.0K**.

- **-F**\
  Write a sign of the type behind the name:
  **/**
  for a directory,
  **\***
  for a file that can be run,
  **@**
  for a symbolic link,
  **|**
  for a FIFO and
  **=**
  for a socket.

- **-p**\
  Write a
  **/**
  behind the name of a directory.

- **-t**\
  Sort by the time, the newest first.

- **-S**\
  Sort by the size, the largest first.

- **-f**\
  Do not sort, and list all names, as with
  **-a**.

- **-r**\
  Reverse the order.

- **-c**\
  Take the time of the last change of the status for
  **-l**
  and
  **-t**.

- **-u**\
  Take the time of the last access for
  **-l**
  and
  **-t**.

- **-d**\
  List a directory itself instead of the names in it.

- **-R**\
  List the directories below as well.

- **-H**\
  Follow the symbolic links that are operands.

- **-L**\
  Follow all symbolic links, so that
  **-l**
  shows what they point to.
  Without
  **-H**
  and
  **-L**,
  the options
  **-d**,
  **-F**
  and
  **-l**
  take a link that is an operand itself.

- **-q**\
  Write
  **?**
  for the characters that cannot be printed.

- **-b**\
  Write the bytes that cannot be printed, the spaces and the backslashes as
  escapes like
  **\\n**
  and
  **\\303**.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **COLUMNS**\
  The width of a line for
  **-C**,
  **-m**
  and
  **-x**.

- **LC_ALL**, **LC_CTYPE**, **LANG**\
  A UTF-8 locale prints the characters of UTF-8 as they are.

- **TZ**\
  The time zone of the long format, which is sent to the service of time zones
  **tzd**(1).
  Without it, the zone is the one of the service.

## EXIT STATUS

- **0**\
  All was listed.

- **1**\
  A file in a directory could not be read.

- **2**\
  An option was wrong, a
  *file*
  could not be found or read, a directory came round again with
  **-RL**,
  or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	coreutils:fstatat()	missing
```

## EXAMPLES

List all files with their details, the newest last:

```
ls -latr
```

Show the five largest files of a directory:

```
ls -S /var/log | head -n 5
```

List a tree with the types marked:

```
ls -RF src
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**ls**
follows POSIX.1-2024 (Issue 8).
**-b**
and
**-h**
are extensions.

### GNU Coreutils

Compared with GNU
**ls**
9\.7:

- The output and the exit status are the same as the ones of GNU
  **ls**
  with
  **POSIXLY_CORRECT**,
  which counts blocks of 512 bytes; without it GNU
  **ls**
  counts blocks of 1024.

- GNU
  **ls**
  sorts by the time of
  **-c**
  or
  **-u**
  also without
  **-t**
  and
  **-l**,
  which POSIX does not ask for.

- On a terminal GNU
  **ls**
  quotes the names for the shell, and with control characters in the names of a
  UTF-8 locale it pads the columns differently.

- GNU
  **ls**
  also has
  **-B**,
  **-D**,
  **-G**,
  **-I**,
  **-N**,
  **-Q**,
  **-T**,
  **-U**,
  **-v**,
  **-w**,
  **-X**,
  **-Z**,
  colors, the long forms like
  **--all**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *ls: cannot access 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

[**du**(1)](du.1.md),
[**stat**(1)](stat.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**ls**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ls.html>
