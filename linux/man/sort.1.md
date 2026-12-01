# SORT(1)

## NAME

sort - sort, merge or check the lines of files

## SYNOPSIS

**sort**
\[**-bdfghiMnRrsuVz**\]
\[**-k**
*key*\] ...
\[**-t** *char*\]
\[**-o** *output*\]
\[<b>--files0-from=</b>*file*<b>\]</b>
\[*file* ...\]

**sort**
**-m**
\[*option* ...\]
\[*file* ...\]

**sort**
**-c**|**-C**
\[*option* ...\]
\[*file*\]

## DESCRIPTION

**sort**
writes the lines of all
*file*s,
or of the standard input without one or for
**-**,
in order.
The lines are compared by their bytes, or by their keys, and lines with the
same keys by their bytes as a whole.
A last line without a newline gets one.
All of the input is kept in memory.

### Keys

A
*key*
of
**-k**
is
*start*\[*,end*\]:
the part of the line from the field and the character of
*start*
up to the ones of
*end*,
or up to the end of the line without it.
Both are
*field*\[*.char*\],
counted from 1, where the char 0 of an
*end*
is the end of its field.
The options
**b**,
**d**,
**f**,
**g**,
**h**,
**i**,
**M**,
**n**,
**R**,
**r**
and
**V**
can follow them and are taken for this key instead of the ones of the whole
line, where
**b**
behind the
*start*
or the
*end*
skips the blanks in front of that one.

The fields start with the blanks in front of them, or are apart by the
character of
**-t**.

## OPTIONS

### Order

- **-b**\
  Skip the blanks at the start of the keys.

- **-d**\
  Take only blanks, letters and digits.

- **-f**\
  Take lower case letters as capitals.

- **-i**\
  Take only the printable characters.

- **-n**\
  Compare numbers with a sign, digits and a decimal point at the start of the
  key; a key without one is 0.

- **-g**\
  Compare floating point numbers like
  **1e3**.

- **-h**\
  Compare numbers with a unit like
  **2K**
  or
  **1M**.

- **-M**\
  Compare the names of the months, like
  **Jan**,
  behind the keys that are none.

- **-V**\
  Compare versions, with the numbers in them as numbers.

- **-R**\
  Put the keys into a random order, where lines with the same key stay together.

- **-r**\
  Reverse the order.

### Others

- **-k** *key*\
  Sort by the
  *key*,
  and by the next one of several when two lines have the same.

- **-t** *char*\
  The fields are apart by the character
  *char*.

- **-s**\
  Keep lines with the same keys in their order, instead of comparing them as a
  whole.

- **-u**\
  Write only the first of the lines with the same keys, or with
  **-c**
  check that there are no such lines.

- **-m**\
  Merge the files, which are sorted already.

- **-c**\
  Check that the input is sorted, and report the first line that is not.

- **-C**\
  The same without the report.

- **-o** *output*\
  Write to the file
  *output*,
  which may be one of the inputs.

- **-z**\
  The lines end with a zero byte instead of a newline.

- <b>--files0-from=</b>*file*\
  Take the names of the files from the
  *file*,
  where a zero byte ends each one.

- **-S** *size*\
  **-T** *dir*\
  <b>--parallel=</b>*n*\
  Taken for GNU
  **sort**,
  without an effect.

Some options have the long forms of GNU as well, like
**--unique**
for
**-u**.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The lines were written, or with
  **-c**
  or
  **-C**
  they were sorted.

- **1**\
  With
  **-c**
  or
  **-C**,
  the lines were not sorted.

- **2**\
  An option was wrong, a file could not be read, or the output could not be
  written.

## DIAGNOSTICS

A wrong option or key gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
0	errno	coreutils:sort	list:2: disorder: apple
```

## EXAMPLES

Sort the lines of a file into itself:

```
sort -o names.txt names.txt
```

Sort a table by its third column as numbers, the largest first:

```
sort -t : -k 3,3nr /etc/passwd
```

Count the words of a text, the most frequent first:

```
tr -cs '[:alpha:]' '\n' < text | sort | uniq -c | sort -nr
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**sort**
follows POSIX.1-2024 (Issue 8).
**-g**,
**-h**,
**-M**,
**-R**,
**-s**,
**-V**,
**-z**,
**--files0-from**
and the options without an effect are extensions.
Only the POSIX locale is supported, which the standard allows, so the lines
are compared by their bytes.

### GNU Coreutils

Compared with GNU
**sort**
9\.7:

- The output and the exit status are the same, apart from the random order of
  **-R**.

- GNU
  **sort**
  also has
  **--debug**,
  **--random-source**,
  **--sort**,
  **--compress-program**,
  the long forms with values like
  **--key**
  and
  **--check=quiet**,
  **--help**
  and
  **--version**,
  and uses files for an input larger than its memory.

- The diagnostics have the form described above instead of the
  *sort: list:<!-- -->2: disorder: apple*
  form of GNU.

## SEE ALSO

[**comm**(1)](comm.1.md),
[**join**(1)](join.1.md),
[**uniq**(1)](uniq.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**sort**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sort.html>
