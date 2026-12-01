# WHOAMI(1)

## NAME

whoami - write the name of the effective user

## SYNOPSIS

**whoami**

## DESCRIPTION

**whoami**
writes the name of the effective user of the process, from
*/etc/passwd*,
or the number if the user has no name there or the file cannot be read.

## OPTIONS

None; an argument of
**--**
is taken and left out.

## EXIT STATUS

- **0**\
  The name was written.

- **1**\
  There was an operand.

- **3**\
  The name could not be written.

## DIAGNOSTICS

An operand gives the line
*invalid argument*
and the usage.
A failure of writing writes nothing.

## EXAMPLES

Refuse to run as root:

```
[ "$(whoami)" != root ] || { echo "not as root" >&2; exit 1; }
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**whoami**
utility;
**id -un**
is the portable form.

### GNU Coreutils

Compared with GNU
**whoami**
9\.7:

- The output and the exit status are the same, but for an error of writing,
  which GNU
  **whoami**
  tells with
  *whoami: write error: No space left on device*
  and the status 1.

- GNU
  **whoami**
  asks the C library, which also knows the users of other databases like
  LDAP; here only
  */etc/passwd*
  counts.
  For a user without a name GNU
  **whoami**
  fails instead of writing the number.

- GNU
  **whoami**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *whoami: extra operand 'x'*
  form of GNU.

## SEE ALSO

[**id**(1)](id.1.md),
[**logname**(1)](logname.1.md)
