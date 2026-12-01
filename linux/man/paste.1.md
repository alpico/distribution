# PASTE(1)

## NAME

paste - join the lines of files

## SYNOPSIS

**paste**
\[**-sz**\]
\[**-d** *list*\]
\[*file* ...\]

## DESCRIPTION

**paste**
joins the lines of the files with the same number into one line, apart by
tabs, and writes it.
A file that has ended gives empty lines while another one has lines left.
Each
**-**
takes the next line of the standard input in its turn, and without a
*file*
the standard input is the only one.

With
**-s**
the lines of each file are joined into one line instead, one file after the
other; an empty file gives an empty line.

Without
**-s**,
a file that cannot be opened stops
**paste**
before it writes anything.
With
**-s**
that file is left out, and the others are joined.

## OPTIONS

- **-d** *list*\
  Put the characters of the
  *list*
  between the lines instead of tabs, one after the other and from the start
  again when the list ends.
  They start again for each line, or for each file with
  **-s**.
  **\\n**,
  **\\t**,
  **\\\\**
  and
  **\\0**
  stand for a newline, a tab, a backslash and no character, and
  **\\b**,
  **\\f**,
  **\\r**
  and
  **\\v**
  for a backspace, a form feed, a carriage return and a vertical tab.

- **-s**\
  Join the lines of each file instead.

- **-z**\
  Lines end with a NUL byte instead of a newline.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were joined.

- **1**\
  An option was wrong, a file could not be opened or read, or the output could
  not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call or what was wrong, and the name, for example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

Put two lists side by side:

```
paste names.txt numbers.txt
```

Join all lines of a file with commas:

```
paste -s -d , list.txt
```

Put each two lines of the input into one:

```
paste - - < pairs.txt
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**paste**
follows POSIX.1-2024 (Issue 8).
Up to 1024 files can be joined, more than the 12 the standard asks for.
The escapes
**\\b**,
**\\f**,
**\\r**
and
**\\v**,
**-z**,
and the standard input without a
*file*
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**paste**
9\.7:

- The output and the exit status are the same.

- GNU
  **paste**
  also has the long forms like
  **--delimiters**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *paste: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**cut**(1)](cut.1.md),
[**join**(1)](join.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**paste**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/paste.html>
