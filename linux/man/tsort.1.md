# TSORT(1)

## NAME

tsort - sort items in the order of their pairs

## SYNOPSIS

**tsort**
\[**-w**\]
\[*file*\]

## DESCRIPTION

**tsort**
reads pairs of items from the
*file*,
or from the standard input without one or for
**-**,
and writes all items, one per line, so that the first item of each pair comes
before the second one.
The items are apart by spaces, tabs or newlines.
A pair of the same item only tells that the item is there.

An item that no other one has to come before is written first, the smallest
of them by its bytes at the start, and the items after it as soon as all their
items before are written.
A loop of pairs is told on the standard error with its items, and broken at
the pair that closes it.

## OPTIONS

- **-w**\
  Exit with the number of the loops, at most 125.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The items were written, and there was no loop.

- **1**\
  There was a loop, the input had an odd number of items, an option was wrong,
  or a file could not be read or written.

With
**-w**
a loop gives the number of the loops instead.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors and the loops are written as lines of tab-separated fields: the
error number, the word
**errno**,
what was wrong, and more about it, for example

```
0	errno	coreutils:input contains a loop	-
0	errno	coreutils:loop	a
0	errno	coreutils:loop	b
```

## EXAMPLES

Find an order to build some parts in, where each line names a part and one it
needs:

```
tsort needs.txt | tac
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**tsort**
follows POSIX.1-2024 (Issue 8), also its new
**-w**.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**tsort**
9\.7:

- Without loops the items are written in the same order, and the exit status is
  the same.

- With loops GNU
  **tsort**
  often breaks them at other pairs, so that the order of the items and the
  loops that are told differ; POSIX leaves both open.

- GNU
  **tsort**
  has no
  **-w**,
  and also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *tsort: -: input contains a loop:*
  form of GNU.

## SEE ALSO

[**sort**(1)](sort.1.md),
[**tac**(1)](tac.1.md)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**tsort**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/tsort.html>
