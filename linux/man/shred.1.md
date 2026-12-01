# SHRED(1)

## NAME

shred - overwrite files to hide their content

## SYNOPSIS

**shred**
\[**-fuvxz**\]
\[**-n** *passes*\]
\[**-s** *size*\]
\[**--remove**\[=*how*\]\]
\[<b>--random-source=</b>*file*<b>\]</b>
*file*
\[*file* ...\]

## DESCRIPTION

**shred**
overwrites every
*file*
three times with random bytes, so that its content cannot be read back from
the device, and writes every pass out to it before the next one.
A
*file*
of
**-**
is the standard output.
The size is the one of the file, rounded up to a whole block, which can also
be a device.

The random bytes are the stream of AES in counter mode of the kernel with a
random key, or the bytes of
*/dev/urandom*
if the kernel does not offer it.

Overwriting does not reach the old content on file systems that write
somewhere else, like the ones with copy on write or with a journal of the
data, nor the blocks that a flash device keeps aside.

## OPTIONS

- **-n** *passes*, <b>--iterations=</b>*passes*\
  Overwrite so many times instead of three.

- **-s** *size*, <b>--size=</b>*size*\
  Overwrite so many bytes, with a unit like
  **K**,
  **KB**,
  **M**
  or
  **G**
  as
  [**truncate**(1)](truncate.1.md)
  takes it.

- **-x**, **--exact**\
  Do not round the size up to a whole block.

- **-z**, **--zero**\
  Write zeros as the last pass, to hide the shredding.

- **-f**, **--force**\
  Change the mode of a file that is not writable to 200, writable for the owner alone, to write it; it stays so.

- **-u**\
  Remove the file afterwards, as
  **--remove=wipesync**
  does.

- **--remove**\[=*how*\]\
  Remove the file afterwards:
  **unlink**
  removes it as it is,
  **wipe**
  renames it first to names of zeros that get shorter, and
  **wipesync**,
  the default, also syncs the directory after every step.

- **-v**, **--verbose**\
  Tell every pass and step on the standard error.

- <b>--random-source=</b>*file*\
  Take the random bytes from the
  *file*.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  All files were overwritten, and removed if asked.

- **1**\
  An option was wrong, or a
  *file*
  could not be opened, written or removed.

## DIAGNOSTICS

A wrong option or value gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what failed, and the name, for example

```
2	errno	coreutils:failed to open for writing	missing
```

## EXAMPLES

Overwrite and remove a file with a key:

```
shred -u secret.key
```

Overwrite a whole disk once and then with zeros:

```
shred -v -n 1 -z /dev/sdX
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**shred**
utility.

### GNU Coreutils

Compared with GNU
**shred**
9\.7:

- The sizes, the removal, the messages of
  **-v**
  and the exit status are the same.

- With more than three passes GNU
  **shred**
  writes some of them with fixed patterns like
  *ffffff*;
  here every pass is random.

- GNU
  **shred**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *shred: missing: failed to open for writing: No such file or directory*
  form of GNU.

## SEE ALSO

[**rm**(1)](rm.1.md),
[**truncate**(1)](truncate.1.md)
