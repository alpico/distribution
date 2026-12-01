# JOIN(1)

## NAME

join - join the lines of two sorted files on a field

## SYNOPSIS

**join**
\[**-iz**\]
\[**-a**
*file_number*\]
\[**-v**
*file_number*\]
\[**-e** *string*\]
\[**-o** *list*\]
\[**-t** *char*\]
\[**-j** *field*\]
\[**-1** *field*\]
\[**-2** *field*\]
\[**--header**\]
\[**--check-order**|**--nocheck-order**\]
*file1*
*file2*

## DESCRIPTION

**join**
writes a line for every pair of lines of
*file1*
and
*file2*
that have the same join field: the join field, the other fields of the line of
*file1*,
and then the ones of the line of
*file2*.
A
*file*
of
**-**
is the standard input.

The fields are apart by blanks, where the ones at the start and the end of the
line do not count, and they are written apart by a space.
The join field is the first one.
Both files have to be sorted by their join fields in the order of their
bytes, as
**sort -k**
*field*<b>,</b>*field*
does in the POSIX locale.

After a line without a partner, a line out of order is reported once for each
file, and the exit status is 1.

## OPTIONS

- **-a** *file_number*\
  Write the lines of file 1 or 2 that have no partner as well.

- **-v** *file_number*\
  Write only the lines of file 1 or 2 that have no partner.

- **-e** *string*\
  Write the
  *string*
  for a field of
  **-o**
  that a line does not have.

- **-o** *list*\
  Write the fields of the
  *list*
  instead, which are apart by commas or blanks:
  **0**
  for the join field and
  *file_number*<b>.</b>*field*
  for the others, like
  **0,1.2,2.3**.
  **auto**
  takes the fields of the first lines of both files.

- **-t** *char*\
  The fields are apart by the character
  *char*
  in the input and in the output, and every one counts, also at the start and
  at the end.
  An empty
  *char*
  makes the whole line one field.

- **-1** *field*, **-2** *field*\
  The join field of file 1 or file 2 is the
  *field*,
  counted from 1.

- **-j** *field*\
  The join field of both files is the
  *field*.

- **-i**, **--ignore-case**\
  Compare the join fields without the case of the letters of ASCII.

- **-z**, **--zero-terminated**\
  The lines end with a zero byte instead of a newline.

- **--header**\
  The first lines of both files are a pair, whatever their join fields are.

- **--check-order**\
  Report a line out of order at once, and stop.

- **--nocheck-order**\
  Do not look for lines out of order.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All was written.

- **1**\
  An option was wrong, a file could not be read, a file was out of order, or the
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
2	errno	coreutils:open()	missing
```

## EXAMPLES

Put the prices next to the names:

```
join names.txt prices.txt
```

Join two tables of
*/etc/passwd*
style on their third field, and keep the users without a group:

```
join -t : -1 4 -2 3 -a 1 -o 1.1,2.1 users groups
```

List the names of the first file that the second one lacks:

```
join -v 1 all.txt done.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**join**
follows POSIX.1-2024 (Issue 8).
**-i**,
**-j**,
**-z**,
**--header**,
**--check-order**,
**--nocheck-order**
and
**-o auto**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**join**
9\.7:

- The output and the exit status are the same.

- GNU
  **join**
  also takes the fields of
  **-o**
  spread over more arguments, like
  **-o 1.2 2.2**,
  and has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *join: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**comm**(1)](comm.1.md),
[**paste**(1)](paste.1.md),
[**sort**(1)](sort.1.md),
[**uniq**(1)](uniq.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**join**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/join.html>
