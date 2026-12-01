# STTY(1)

## NAME

stty - write or change the settings of a terminal

## SYNOPSIS

**stty**
\[**-F**
*device*\]
\[**-a**|**-g**\]

**stty**
\[**-F**
*device*\]
*setting*
\[*setting* ...\]

## DESCRIPTION

**stty**
writes the settings of the terminal of the standard input, or changes them.
Without a
*setting*
it writes the speed, the line discipline and the settings that differ from
**sane**.

### Settings

A flag turns on with its name and off with a
**-**
in front, like
**echo**
and
**-echo**:

- Control\
  **parenb**,
  **parodd**,
  **cmspar**,
  **cs5** to **cs8**,
  **hupcl** or **hup**,
  **cstopb**,
  **cread**,
  **clocal**,
  **crtscts**.

- Input\
  **ignbrk**,
  **brkint**,
  **ignpar**,
  **parmrk**,
  **inpck**,
  **istrip**,
  **inlcr**,
  **igncr**,
  **icrnl**,
  **ixon**,
  **ixoff** or **tandem**,
  **iuclc**,
  **ixany** or **decctlq**,
  **imaxbel**,
  **iutf8**.

- Output\
  **opost**,
  **olcuc**,
  **ocrnl**,
  **onlcr**,
  **onocr**,
  **onlret**,
  **ofill**,
  **ofdel**,
  and the delays
  **nl0**,
  **nl1**,
  **cr0** to **cr3**,
  **tab0** to **tab3**,
  **bs0**,
  **bs1**,
  **vt0**,
  **vt1**,
  **ff0**,
  **ff1**.

- Local\
  **isig**,
  **icanon**,
  **iexten**,
  **echo**,
  **echoe** or **crterase**,
  **echok**,
  **echonl**,
  **noflsh**,
  **xcase**,
  **tostop**,
  **echoprt** or **prterase**,
  **echoctl** or **ctlecho**,
  **echoke** or **crtkill**,
  **flusho**,
  **extproc**.

Other settings:

- *char value*\
  Set the special character
  **intr**,
  **quit**,
  **erase**,
  **kill**,
  **eof**,
  **eol**,
  **eol2**,
  **swtch**,
  **start**,
  **stop**,
  **susp**,
  **rprnt**,
  **werase**,
  **lnext**
  or
  **discard**
  to a character, written as it is, as
  <b>^</b>*c*
  for a control character, or as
  **undef**
  or
  **^-**
  for none.

- **min** *n*, *time* **n**\
  The bytes that a read waits for, and the tenths of a second, without
  **icanon**.

- *speed*, **ispeed** *speed*, **ospeed** *speed*\
  The speed of both directions, of the input or of the output.

- **rows** *n*, *cols* **n**, *columns* **n**\
  The size of the terminal.

- **line** *n*\
  The line discipline.

- **size**, **speed**\
  Write the rows and the columns, or the speed.

- **drain**, **-drain**\
  Wait until the output is written before the change, which is the default, or
  not.

- *saved*\
  Take the settings of the form of
  **-g**,
  which keeps the line discipline.

- Combinations\
  **sane**
  sets the usual values,
  **raw**
  and
  **-cooked**
  turn off the processing of input and output, and
  **cooked**
  and
  **-raw**
  turn it on;
  **cbreak**,
  **evenp** or **parity**,
  **oddp**,
  **nl**,
  **ek**,
  **crt**,
  **dec**,
  **litout**,
  **pass8**,
  **lcase** or **LCASE**,
  and
  **tabs**
  set the groups of flags of their names, and their negations the others.

## OPTIONS

- **-a**\
  Write all settings.

- **-g**\
  Write the settings in a form that
  **stty**
  takes back.

- **-F** *device*\
  Take the terminal
  *device*
  instead of the standard input.

The options have the long forms of GNU as well:
**--all**,
**--save**
and
**--file**.

## ENVIRONMENT

- **COLUMNS**\
  The width of the lines, if the standard output is not a terminal with a width.

## EXIT STATUS

- **0**\
  The settings were written or changed.

- **1**\
  An option or a setting was wrong, the terminal could not be read or changed,
  or the output could not be written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
what was wrong, and the setting or the device, for example

```
0	errno	coreutils:invalid argument	bogus
```

## EXAMPLES

Read a password without echo:

```
stty -echo; read pw; stty echo
```

Save the settings and give them back later:

```
saved=$(stty -g)
stty raw -echo
stty "$saved"
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**stty**
follows POSIX.1-2024 (Issue 8).
**-F**,
the flags and combinations other than the ones in the standard, like
**iutf8**,
**crtscts**
and
**raw**,
**rows**,
**cols**,
**line**,
**size**,
**speed**
and
**drain**
are extensions.

### GNU Coreutils

Compared with GNU
**stty**
9\.7:

- The output and the settings are the same.

- GNU
  **stty**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *stty: invalid argument 'bogus'*
  form of GNU, and some failures of GNU
  **stty**
  are told by the error of the system.

## SEE ALSO

**tput**(1),
**termios**(3)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**stty**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/stty.html>
