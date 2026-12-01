# COMM(1)

## NAME

comm - compare two sorted files line by line

## SYNOPSIS

**comm**
\[**-123z**\]
\[**--check-order**|**--nocheck-order**\]
\[<b>--output-delimiter=</b>*string*\]
\[**--total**\]
*file1*
*file2*

## DESCRIPTION

**comm**
reads two sorted files and writes three columns: the lines only in
*file1*,
the lines only in
*file2*,
and the lines in both.
The second column starts with a tab, the third with two, without the tabs of
the columns that are left out.
A
*file*
of
**-**
is the standard input.
The lines are compared by their bytes.

A line that is out of order is told once for each file after a line without a
partner was written, and the exit status is 1 then.

## OPTIONS

- **-1**\
  Leave out the lines only in
  *file1*.

- **-2**\
  Leave out the lines only in
  *file2*.

- **-3**\
  Leave out the lines in both files.

- **-z**\
  Lines end with a NUL byte instead of a newline.

- **--check-order**\
  Tell a line that is out of order at once and stop.

- **--nocheck-order**\
  Do not look at the order.

- <b>--output-delimiter=</b>*string*\
  Put the
  *string*
  in front of the columns instead of a tab.

- **--total**\
  Write the number of the lines of each column and the word
  *total*
  at the end.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The files were compared.

- **1**\
  An option or an operand was wrong, a file could not be opened or read, a file
  was out of order, or the output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call or what was wrong, and the name, for example

```
0	errno	coreutils:is not in sorted order	file 1
```

## EXAMPLES

Write the lines that are only in the new list:

```
comm -13 old.txt new.txt
```

Write the lines that two lists share, sorting them first:

```
sort a.txt > a.sorted; sort b.txt > b.sorted
comm -12 a.sorted b.sorted
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**comm**
follows POSIX.1-2024 (Issue 8).
For files that are not sorted the standard leaves the output open; the exit
status is 1 then.
**-z**,
**--check-order**,
**--nocheck-order**,
**--output-delimiter**
and
**--total**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**comm**
9\.7:

- The output and the exit status are the same.

- GNU
  **comm**
  compares the lines by the collation of the locale, and also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *comm: file 1 is not in sorted order*
  form of GNU.

## SEE ALSO

**diff**(1),
[**join**(1)](join.1.md),
[**sort**(1)](sort.1.md),
[**uniq**(1)](uniq.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**comm**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/comm.html>
