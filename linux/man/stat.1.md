# STAT(1)

## NAME

stat - show the status of files or of file systems

## SYNOPSIS

**stat**
\[**-fLt**\]
\[**-c** *format*\]
\[<b>--printf=</b>*format*<b>\]</b>
*file*
\[*file* ...\]

## DESCRIPTION

**stat**
writes the status of every
*file*:
its size, blocks, type, mode, owner, device, inode, links and times, like

```
  File: notes.txt
  Size: 5000      	Blocks: 16         IO Block: 4096   regular file
Device: 254,0	Inode: 6429441     Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/   alice)   Gid: ( 1000/   staff)
Access: 2026-11-04 09:06:12.123456789 +0100
Modify: 2026-11-04 09:06:12.123456789 +0100
Change: 2026-11-04 09:06:12.123456789 +0100
 Birth: 2026-11-04 09:06:12.119456789 +0100
```

A symbolic link is shown itself, with its target behind
**->**,
and a device with its major and minor number.
A
*file*
of
**-**
is the standard input.

### Formats

The
*format*
of
**-c**
and
**--printf**
is written for every
*file*,
where a
**%**
starts a value.
Between the
**%**
and the letter may come the flags
**-**
to pad on the right,
**0**
to pad with zeros,
**#**
for a
**0**
or a
**0x**
in front of an octal or a hex number, and
**+**
or a space in front of the seconds; a width; and a
**.**
with a precision, which cuts a text, gives a number at least so many digits,
and gives the seconds of
**%X**,
**%Y**,
**%Z**
and
**%W**
a fraction of so many digits, or nine for a
**.**
alone.
**%%**
is a
**%**.
A letter that is not known is written as
**?**,
a
**%**
without a letter is an error.

The values of a file:

- **%n**, **%N**\
  The name, and the name in quotes with the target of a link.

- **%s**, **%b**, **%B**\
  The size in bytes, the allocated blocks and the size of one, 512.

- **%o**\
  The best size of a block for I/O.

- **%F**\
  The type, like
  *regular file*.

- **%a**, **%A**, **%f**\
  The access rights in octal and as text, and the whole mode in hex.

- **%u**, **%U**, **%g**, **%G**\
  The owner and the group as number and as name.

- **%i**, **%h**\
  The inode and the number of links.

- **%d**, **%D**, **%Hd**, **%Ld**\
  The device of the file in decimal and in hex, and its major and minor number.

- **%r**, **%R**, **%Hr**, **%Lr**, **%t**, **%T**\
  The device that a special file stands for in decimal and in hex, its major
  and minor number, and these two in hex.

- **%m**\
  The mount point.

- **%C**\
  The SELinux security context.

- **%X**, **%Y**, **%Z**, **%W**\
  The seconds since 1970 of the last access, the last change, the last change
  of the status and the birth, or 0 when the birth is not known.

- **%x**, **%y**, **%z**, **%w**\
  These times as local date, or
  **-**
  for a birth that is not known.

The values of a file system with
**-f**:

- **%n**, **%i**, **%l**\
  The name of the file, the id of the file system in hex, and the length of
  the longest name.

- **%t**, **%T**\
  The type in hex, and the name of its driver in the kernel, like
  *ext4*,
  or
  **?**
  when
  */proc/self/mountinfo*
  cannot be read.

- **%s**, **%S**\
  The size of a block and of the fundamental one.

- **%b**, **%f**, **%a**\
  The fundamental blocks in total, the free ones and the ones that others than
  root may use.

- **%c**, **%d**\
  The inodes in total and the free ones.

## OPTIONS

- **-c** *format*, <b>--format=</b>*format*\
  Write the
  *format*
  with a newline behind it instead of the status.

- <b>--printf=</b>*format*\
  Write the
  *format*
  without a newline, where the backslash escapes
  **\\a**,
  **\\b**,
  **\\e**,
  **\\f**,
  **\\n**,
  **\\r**,
  **\\t**,
  **\\v**,
  <b>\\</b>*ooo*
  in octal and
  **\\x**<i>hh</i>
  in hex are the bytes, and any other byte behind a backslash is itself.

- **-f**, **--file-system**\
  Show the file systems of the files.

- **-L**, **--dereference**\
  Follow symbolic links.

- **-t**, **--terse**\
  Write the values in one line, as the format

```
%n %s %b %f %u %g %D %i %h %t %T %X %Y %Z %W %o
```

or with
**-f**

```
%n %i %l %t %s %S %b %f %a %c %d
```

The long options take their value after a
**=**
or in the next argument.
An argument of
**--**
ends the options.

## ENVIRONMENT

- **TZ**\
  The time zone of the dates, which is sent to the service of time zones
  **tzd**(1).
  Without it, the zone is the one of the service.

## EXIT STATUS

- **0**\
  The status of all files was written.

- **1**\
  An option or a format was wrong, a
  *file*
  was not found, its mount point or its context could not be found, or the
  output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	coreutils:statx()	missing
0	errno	coreutils:invalid directive	%5
```

## EXAMPLES

Write the size of a file:

```
stat -c %s notes.txt
```

Write the time of the last change with milliseconds:

```
stat --printf='%n\t%.3Y\n' *.log
```

Show the free space of the file system of the current directory:

```
stat -f -c '%a blocks of %S bytes free on %T' .
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**stat**
utility.

### GNU Coreutils

Compared with GNU
**stat**
9\.7:

- The output and the exit status are the same, also for the formats with flags,
  widths and precisions.

- The type of a file system of
  **%T**
  is the name of the driver from the mounts of the kernel, like
  *ext4*
  and
  *vfat*,
  where GNU
  **stat**
  has its own names for the numbers of the types, like
  *ext2/ext3*
  and
  *msdos*.

- A directory that is bound to another place of the same file system is its own
  mount point for
  **%m**,
  where GNU
  **stat**
  writes the mount point of the file system around it.

- GNU
  **stat**
  quotes the names of
  **%N**
  for the shell when they need it.
  With a width smaller than a time with a fraction it may add a space.

- GNU
  **stat**
  warns about an unknown escape of
  **--printf**.

- GNU
  **stat**
  also has
  **--cached**,
  abbreviations of the long options,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *stat: cannot statx 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

[**ls**(1)](ls.1.md),
[**df**(1)](df.1.md),
**statx**(2),
**statfs**(2)
