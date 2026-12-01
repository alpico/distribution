# TEST(1)

## NAME

test, \[, \[\[ - check files, strings and integers

## SYNOPSIS

**test**
\[*expression*\]

**\[**
\[*expression*\]
**\]**

**\[\[**
\[*expression*\]
**\]\]**

## DESCRIPTION

**test**
evaluates the
*expression*
and exits with 0 if it is true and with 1 if not.
Called as
**\[**,
its last argument has to be
**\]**,
and called as
**\[\[**,
it has to be
**\]\]**.
Each operator and each value is an argument of its own.

Up to four arguments are read by the rules of POSIX: none is false, one is
true if it is not empty, a binary operator in the middle of three comes
first, and a
**!**
in front negates the rest.

### Files

A file named by a symbolic link is the one it points to, except for
**-h**
and
**-L**.

- **-e** *file*\
  The file is there.

- **-f** *file*, **-d** *file*, **-h** *file*, **-L** *file*, **-p** *file*, **-S** *file*, **-b** *file*, **-c** *file*\
  It is a regular file, a directory, a symbolic link, a FIFO, a socket, a block
  or a character device.

- **-r** *file*, **-w** *file*, **-x** *file*\
  It can be read, written, or executed or searched.

- **-s** *file*\
  It is not empty.

- **-u** *file*, **-g** *file*, **-k** *file*\
  It has the set-user-ID, the set-group-ID or the sticky bit.

- **-O** *file*, **-G** *file*\
  Its owner or its group is the effective one of the process.

- **-N** *file*\
  It was changed after it was read the last time.

- *file1* **-nt** *file2*, *file1* **-ot** *file2*\
  *file1*
  was changed after or before
  *file2*,
  or only one of them is there, which counts as the newer one.

- *file1* **-ef** *file2*\
  Both are the same file.

- **-t** *fd*\
  The file descriptor is a terminal.

### Strings

- **-n** *string*, **-z** *string*\
  The
  *string*
  is not empty, or empty.

- *s1* **=** *s2*, *s1* **==** *s2*, *s1* **!=** *s2*\
  The strings are the same, or not.

- *s1* **\<** *s2*, *s1* **>** *s2*\
  *s1*
  comes before or after
  *s2*
  by their bytes.

### Integers

- *n1* **-eq** *n2*, **-ne**, **-lt**, **-le**, **-gt**, **-ge**\
  The integers are equal, not equal, less, less or equal, greater, or greater or
  equal.
  **-l** *string*
  stands for the length of a string.

### Combinations

- **!** *expression*\
  The
  *expression*
  is false.

- *e1* **-a** *e2*, *e1* **-o** *e2*\
  Both are true, or one of them;
  **-a**
  binds stronger.

- **(** *expression* **)**\
  Group.

## EXIT STATUS

- **0**\
  The
  *expression*
  is true.

- **1**\
  The
  *expression*
  is false or missing.

- **2**\
  The
  *expression*
  is wrong, like an integer that is none.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
what was wrong, and the argument it is about.

## EXAMPLES

Make a directory if it is not there:

```
[ -d build ] || mkdir build
```

Check that a variable has a number above 10:

```
test "$n" -gt 10 && echo many
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**test**
follows POSIX.1-2024 (Issue 8).
The results of more than four arguments are left open by the standard; they
are read with
**-a**,
**-o**
and parentheses as in older versions of it.
**-O**,
**-G**,
**-N**,
**-k**,
**==**
and
**-l**
are extensions.
Only the POSIX locale is supported, which the standard allows, so
**\<**
and
**>**
compare bytes.

### GNU Coreutils

Compared with GNU
**test**
9\.7:

- The results and the exit statuses are the same.

- GNU
  **test**
  also has
  **--help**
  and
  **--version**
  as the only argument of
  **\[**.

- The diagnostics have the form described above instead of the
  *test: invalid integer 'x'*
  form of GNU.

## SEE ALSO

[**expr**(1)](expr.1.md),
**sh**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**test**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/test.html>
