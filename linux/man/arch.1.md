# ARCH(1)

## NAME

arch - write the hardware of the machine

## SYNOPSIS

**arch**

## DESCRIPTION

**arch**
writes the name of the hardware of the machine, like
*x86_64*
or
*aarch64*,
as
**uname -m**
does.

## OPTIONS

None; an argument of
**--**
is taken and left out.

## EXIT STATUS

- **0**\
  The name was written.

- **1**\
  There was an operand.

- **2**\
  The name of the machine could not be found, which only a policy that
  forbids
  **uname**(2)
  causes.

- **3**\
  The name could not be written.

## DIAGNOSTICS

An operand gives the line
*invalid argument*
and the usage.
The failures of the status 2 and 3 write nothing.

## EXAMPLES

Choose a binary for the machine:

```
cp "build/$(arch)/tool" /usr/local/bin/
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**arch**
utility;
**uname -m**
is the portable form.

### GNU Coreutils

Compared with GNU
**arch**
9\.7:

- The output and the exit status are the same, but for an error of writing,
  which GNU
  **arch**
  tells with
  *arch: write error: No space left on device*
  and the status 1.

- GNU
  **arch**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *arch: extra operand 'x'*
  form of GNU.

## SEE ALSO

[**uname**(1)](uname.1.md),
**uname**(2)
