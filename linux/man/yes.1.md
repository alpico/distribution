# YES(1)

## NAME

yes - write a line again and again

## SYNOPSIS

**yes**
\[*string* ...\]

## DESCRIPTION

**yes**
writes the
*string*s,
apart by spaces, or
**y**
without one, as a line again and again, until the output cannot be written,
for example because the reader stopped.

Long lines of up to 256 KiB are written in large blocks, and through a pipe
with the copies of the kernel, so that the output is fast.

## OPTIONS

None; all arguments are written, also the ones that start with
**-**.

## EXIT STATUS

- **1**\
  The output could not be written any more.

When the reader of a pipe stops,
**yes**
usually ends by the signal
**SIGPIPE**
instead.

## DIAGNOSTICS

An error of writing, other than a pipe without a reader, is written as one
line of tab-separated fields: the error number, the word
**errno**,
and the place of the failed call, for example

```
28	errno	yes:write()
```

## EXAMPLES

Answer all questions of a program with yes:

```
yes | apt-get install foo
```

Make a file of a million lines:

```
yes "a line of text" | head -n 1000000 > big.txt
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**yes**
utility.

### GNU Coreutils

Compared with GNU
**yes**
9\.7:

- The output and the exit status are the same.

- GNU
  **yes**
  takes options: it leaves out the first
  **--**,
  refuses other arguments that start with
  **-**
  before it, and has
  **--help**
  and
  **--version**.
  Here all arguments are written.

- The diagnostics have the form described above instead of the
  *yes: standard output: No space left on device*
  form of GNU.

## SEE ALSO

[**head**(1)](head.1.md),
[**seq**(1)](seq.1.md)
