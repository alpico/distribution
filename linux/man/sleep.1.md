# SLEEP(1)

## NAME

sleep - suspend execution for an interval

## SYNOPSIS

**sleep**
*time* ...

## DESCRIPTION

**sleep**
waits for at least the given
*time*
and exits.
More than one
*time*
are waited for one after the other.

A
*time*
is a decimal number of seconds, which can have a fraction, like
**0.25**,
and one of the units
**s**
for seconds,
**m**
for minutes,
**h**
for hours and
**d**
for days behind it.

## OPTIONS

None.
A first argument of
**--**
is dropped.

## ASYNCHRONOUS EVENTS

A
**SIGALRM**
ends
**sleep**
as the signal does by default, so that the shell sees a status above 128.
Other signals have their default action as well.

## EXIT STATUS

- **0**\
  The time has passed.

- **1**\
  A
  *time*
  was not valid or missing.

## DIAGNOSTICS

A missing
*time*
gives the line
*invalid argument*
and the usage.
A
*time*
that is not valid is reported as one line of tab-separated fields: the number
0, the word
**errno**,
**argument**
and the
*time*.

## EXAMPLES

Run a command after a delay:

```
(sleep 105; command) &
```

Run a command every 37 seconds:

```
while true
do
	command
	sleep 37
done
```

Wait for a minute and a half:

```
sleep 1m 30
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**sleep**
follows POSIX.1-2024 (Issue 8), which asks for a single
*time*
that is a non-negative decimal integer; fractions, units and more than one
*time*
are extensions.
Of the actions the standard allows for
**SIGALRM**,
this version takes the default one, which ends it with the signal.
Times up to 2147483647 seconds, as the standard asks, and beyond are taken.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**sleep**
9\.7:

- The units, the fractions and the sum of more than one
  *time*
  are the same.

- GNU
  **sleep**
  also takes numbers with an exponent like
  **1e3**,
  **inf**
  for ever, and a leading
  **+**
  or space; this version does not.

- GNU
  **sleep**
  exits with 0 for
  **sleep --**
  alone; this version gives the usage, as there is no
  *time*
  behind the
  **--**.

- GNU
  **sleep**
  has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *sleep: message*
  form of GNU.

## SEE ALSO

**nanosleep**(2),
**clock_nanosleep**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**sleep**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sleep.html>
