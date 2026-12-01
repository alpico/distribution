# NL(1)

## NAME

nl - number the lines of files

## SYNOPSIS

**nl**
\[**-p**\]
\[**-b** *type*\]
\[**-d** *delim*\]
\[**-f** *type*\]
\[**-h** *type*\]
\[**-i** *incr*\]
\[**-l** *num*\]
\[**-n** *format*\]
\[**-s** *sep*\]
\[**-v** *startnum*\]
\[**-w** *width*\]
\[*file* ...\]

## DESCRIPTION

**nl**
writes the lines of each
*file*,
or of the standard input without one or for
**-**,
with numbers in front of them.
The numbers go on from one file to the next.

The text is made of logical pages, each with a header, a body and a footer.
A line of nothing but
**\\:\\:\\:**
starts a header,
**\\:\\:**
a body and
**\\:**
a footer; these lines are written as empty lines.
Without them the text is a single body.
A page starts with a header, or with a section that does not follow the one
before it, like a body after a body; the numbers start again there.

A number is written in the
*width*
and is followed by the
*sep*;
a line without a number is written as it is.

## OPTIONS

- **-b** *type*\
  The lines of the body that get a number:
  **a**
  all,
  **t**
  the ones that are not empty,
  **n**
  none, or
  **p**<i>bre</i>
  the ones that match the basic regular expression
  *bre*.
  The default is
  **t**.

- **-h** *type*\
  The same for the header, where the default is
  **n**.

- **-f** *type*\
  The same for the footer, where the default is
  **n**.

- **-d** *delim*\
  The two characters that make the lines of the sections, instead of
  **\\:**.
  A single one keeps
  **:**
  as the second, and an empty one turns the sections off.

- **-i** *incr*\
  Count by this number instead of 1.

- **-l** *num*\
  With the type
  **a**,
  number only each
  *num*th
  one of the empty lines after each other.

- **-n** *format*\
  **rn**
  aligns the numbers right, which is the default,
  **ln**
  left, and
  **rz**
  right with zeros in front.

- **-p**\
  Do not start the numbers again at a new page.

- **-s** *sep*\
  Put this text behind the numbers instead of a tab.

- **-v** *startnum*\
  Start the numbers at this one instead of 1.

- **-w** *width*\
  Write the numbers in this many characters instead of 6.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were numbered.

- **1**\
  An option or a value was wrong, a file could not be opened or read, or the
  output could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call or what was wrong, and more about it, for
example

```
0	errno	coreutils:invalid value	0
```

for
**-w 0**.

## EXAMPLES

Number all lines, also the empty ones:

```
nl -b a notes.txt
```

Number the lines that start with a function name in the zero padded form:

```
nl -b 'p^fn ' -n rz -w 4 main.rs
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**nl**
follows POSIX.1-2024 (Issue 8), where it is part of the X/Open System
Interfaces.
The numbers start again at the start of a logical page, which is a header or
a section that does not follow the one before; the standard does not say more
about when a page starts.
More than one
*file*
is an extension.
The
*bre*
of
**p**<i>bre</i>
is a basic regular expression of POSIX; a backslash in front of a character
that has no meaning with it stands for that character.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**nl**
9\.7:

- The numbered lines are the same.

- GNU
  **nl**
  writes spaces for the width and the separator in front of a line without a
  number, where POSIX asks for the line as it is.

- GNU
  **nl**
  starts the numbers again at every line of a section, also between the header,
  the body and the footer of one page.

- GNU
  **nl**
  also takes the extensions of GNU in
  *bre*,
  like
  **\\|**,
  **\\+**
  and
  **\\w**.

- GNU
  **nl**
  takes
  **-l 0**
  and the long forms like
  **--body-numbering**,
  and also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *nl: invalid line number field width: '0': Numerical result out of range*
  form of GNU.

## SEE ALSO

[**cat**(1)](cat.1.md),
[**pr**(1)](pr.1.md),
**regex**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**nl**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/nl.html>
