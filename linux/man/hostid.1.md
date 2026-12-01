# HOSTID(1)

## NAME

hostid - write the identifier of the host

## SYNOPSIS

**hostid**

## DESCRIPTION

**hostid**
writes the identifier of the host as eight hex digits.
It is the number of four bytes in
*/etc/hostid*,
or else the IPv4 address of the name of the host in
*/etc/hosts*
with its halves swapped, as the C library makes it, or zero.

## OPTIONS

None; an argument of
**--**
is taken and left out.

## FILES

- */etc/hostid*\
  The identifier in the byte order of the machine.

- */etc/hosts*\
  The address of the name of the host.

## EXIT STATUS

- **0**\
  The identifier was written.

- **1**\
  There was an operand.

- **3**\
  The identifier could not be written.

## DIAGNOSTICS

An operand gives the line
*invalid argument*
and the usage.
A failure of writing writes nothing.

## EXAMPLES

Write the identifier for a license:

```
hostid
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**hostid**
utility.

### GNU Coreutils

Compared with GNU
**hostid**
9\.7:

- The output and the exit status are the same, but for an error of writing,
  which GNU
  **hostid**
  tells with
  *hostid: write error: No space left on device*
  and the status 1.

- GNU
  **hostid**
  asks the C library, which also finds a name of the host through DNS; here
  such a name gives zero.

- GNU
  **hostid**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *hostid: extra operand 'x'*
  form of GNU.

## SEE ALSO

**gethostid**(3)
