# CHROOT(1)

## NAME

chroot - run a command in another root directory

## SYNOPSIS

**chroot**
\[**--skip-chdir**\]
*root*
\[*command*
\[*argument* ...\]\]

## DESCRIPTION

**chroot**
makes the directory
*root*
the root directory of the process, changes into it, and runs the
*command*
with its
*argument*s,
which is found in the
**PATH**
of the new root.
Without a
*command*
it runs
**\$SHELL -i**
or
**/bin/sh -i**.
Only root, or a process with
**CAP_SYS_CHROOT**,
may change the root directory.

## OPTIONS

- **--skip-chdir**\
  Stay in the working directory, which is only allowed with the
  *root*
  **/**.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **PATH**\
  The directories of the new root that are searched for the
  *command*.

- **SHELL**\
  The shell that runs without a command, or
  */bin/sh*
  if it is not set.

## EXIT STATUS

- **125**\
  An option was wrong, or the root or the directory could not be changed.

- **126**\
  The
  *command*
  was found but could not run.

- **127**\
  The
  *command*
  was not found.

Otherwise the status is the one of the
*command*.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	coreutils:chroot()	missing
```

## EXAMPLES

Repair a system from a rescue system:

```
mount /dev/sda2 /mnt && chroot /mnt
```

Build in a clean root as a normal user:

```
chroot /srv/build setpriv --reuid=builder --regid=builder \
    --init-groups make -C /src
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**chroot**
utility.

### GNU Coreutils

Compared with GNU
**chroot**
9\.7:

- The commands that run and the exit status are the same.

- GNU
  **chroot**
  changes the user and the groups with
  **--userspec**
  and
  **--groups**,
  which
  **setpriv**(1)
  or
  **su**(1)
  inside the new root do here, and also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *chroot: cannot change root directory to 'missing': No such file or directory*
  form of GNU.

## SEE ALSO

**setpriv**(1),
**unshare**(1),
**chroot**(2)
