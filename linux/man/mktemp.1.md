# MKTEMP(1)

## NAME

mktemp - make a temporary file or directory

## SYNOPSIS

**mktemp**
\[**-dqtu**\]
\[**-p** *directory*\]
\[**--tmpdir**\[=*directory*\]\]
\[<b>--suffix=</b>*suffix*<b>\]</b>
\[*template*\]

## DESCRIPTION

**mktemp**
makes a new file, which only its owner can read and write, and writes its
name.
The name is the
*template*,
where the last run of at least three
**X**
in its last part becomes random letters and digits, or
*tmp.XXXXXXXXXX*
in
**\$TMPDIR**
or
*/tmp*
without a
*template*.
A
*template*
without a directory is taken in the current one.

## OPTIONS

- **-d**\
  Make a directory, which only its owner can use.

- **-p** *directory*, **--tmpdir**<i>\[=</i>**directory**<i>\]</i>\
  Take the
  *template*
  in the
  *directory*,
  or in
  **\$TMPDIR**
  or
  */tmp*
  without one.

- **-t**\
  Take the
  *template*
  as a single name in
  **\$TMPDIR**,
  the
  *directory*
  of
  **-p**
  or
  */tmp*.

- <b>--suffix=</b>*suffix*\
  Put the
  *suffix*
  behind the name.

- **-u**\
  Make nothing, and only write a name.

- **-q**\
  Write no diagnostic when nothing can be made.

The options have the long forms of GNU as well, like
**--directory**
for
**-d**.
An argument of
**--**
ends the options.

## ENVIRONMENT

- **TMPDIR**\
  The directory of the temporary files.

## EXIT STATUS

- **0**\
  The file was made and its name written.

- **1**\
  An option or the
  *template*
  was wrong, nothing could be made, or the name could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
0	errno	coreutils:too few X's in template	aXX
```

## EXAMPLES

Work in a directory of its own that is removed at the end:

```
dir=$(mktemp -d) && trap 'rm -rf "$dir"' EXIT
```

Make a file for a configuration:

```
conf=$(mktemp -t app.XXXXXX --suffix=.conf)
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**mktemp**
utility.

### GNU Coreutils

Compared with GNU
**mktemp**
9\.7:

- The files, their names and the exit status are the same.

- GNU
  **mktemp**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *mktemp: too few X's in template 'aXX'*
  form of GNU.

## SEE ALSO

[**mkdir**(1)](mkdir.1.md),
**mkstemp**(3)
