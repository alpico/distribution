# SHUF(1)

## NAME

shuf - write lines in a random order

## SYNOPSIS

**shuf**
\[**-rz**\]
\[**-n** *count*\]
\[**-o** *file*\]
\[<b>--random-source=</b>*file*<b>\]</b>
\[*file*\]

**shuf**
**-e**
\[*option* ...\]
\[*argument* ...\]

**shuf**
**-i**
*lo*<b>-</b>*hi*
\[*option* ...\]

## DESCRIPTION

**shuf**
writes the lines of the
*file*,
or of the standard input without one or for
**-**,
in a random order, where every order is as likely.
The random numbers come from the kernel.

## OPTIONS

- **-e**\
  Take the
  *argument*s
  as the lines.

- **-i** *lo*<b>-</b>*hi*\
  Take the numbers from
  *lo*
  to
  *hi*
  as the lines.

- **-n** *count*\
  Write at most
  *count*
  lines.

- **-r**\
  Pick every line from all of them, so that a line can come again, without an
  end, or
  *count*
  times with
  **-n**.

- **-o** *file*\
  Write to the
  *file*,
  which may be the input, as that is read first.

- **-z**\
  The lines end with a zero byte instead of a newline.

- <b>--random-source=</b>*file*\
  Take the random bytes from the
  *file*
  as they are, so that the order can be repeated.

The options have the long forms of GNU as well, like
**--head-count**
for
**-n**.
An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The lines were written.

- **1**\
  An option was wrong, the input could not be read, the random source ended, or
  the output could not be written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
what was wrong, and the name or the value, for example

```
0	errno	coreutils:random source ended
```

## EXAMPLES

Pick a random line of a file:

```
shuf -n 1 quotes.txt
```

Throw a die ten times:

```
shuf -r -n 10 -i 1-6
```

Mix the lines of a file in place:

```
shuf -o list.txt list.txt
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**shuf**
utility.

### GNU Coreutils

Compared with GNU
**shuf**
9\.7:

- The lines, their number and the exit status are the same; the order is a
  random one, also with the same
  **--random-source**,
  whose bytes GNU takes in another way.

- GNU
  **shuf**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *shuf: invalid line count: 'x'*
  form of GNU.

## SEE ALSO

[**seq**(1)](seq.1.md),
[**sort**(1)](sort.1.md)
