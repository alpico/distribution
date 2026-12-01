# NPROC(1)

## NAME

nproc - write the number of processors

## SYNOPSIS

**nproc**
\[**--all**\]
\[<b>--ignore=</b>*n*<b>\]</b>

## DESCRIPTION

**nproc**
writes the number of the processors that the process may run on, which
**taskset**(1)
or a cgroup may limit.

## OPTIONS

- **--all**\
  The number of the processors that are present, from
  */sys/devices/system/cpu/present*.

- <b>--ignore=</b>*n*<b>,</b> --ignore *n*\
  Leave out
  *n*
  processors, but write at least one.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The number was written.

- **1**\
  An option or the number of
  **--ignore**
  was wrong.

- **3**\
  The number could not be written.

## DIAGNOSTICS

A wrong option or number gives the line
*invalid argument*
and the usage.
A failure of writing writes nothing.

## EXAMPLES

Build with one job for every processor but one:

```
make -j "$(nproc --ignore=1)"
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**nproc**
utility;
**getconf NPROCESSORS_ONLN**
is a common extension.

### GNU Coreutils

Compared with GNU
**nproc**
9\.7:

- The output and the exit status are the same, but for an error of writing,
  which GNU
  **nproc**
  tells with
  *nproc: write error: No space left on device*
  and the status 1.

- Without
  **--all**
  GNU
  **nproc**
  takes the number of
  **OMP_NUM_THREADS**
  and the limit of
  **OMP_THREAD_LIMIT**,
  which are left out here.

- GNU
  **nproc**
  also takes abbreviations like
  **--al**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *nproc: invalid number: 'x'*
  form of GNU.

## SEE ALSO

**taskset**(1),
**sched_getaffinity**(2)
