# TOUCH(1)

## NAME

touch - change the times of files

## SYNOPSIS

**touch**
\[**-achm**\]
\[**-r**
*ref_file*|**-t**
*time*|**-d**
*date_time*\]
*file*
...

## DESCRIPTION

**touch**
sets the time of the last access and the time of the last change of the data
of each
*file*
to now, or to the time of
**-r**,
**-t**
or
**-d**,
of which one is given at most.
A
*file*
that is not there is made empty, with the permissions 666 without the bits
of the umask.

The times of
**-t**
and
**-d**
are local times in the zone of
**TZ**,
or of the user without it, which the time zone service tells,
or UTC without the service, like
[**date**(1)](date.1.md).

## OPTIONS

- **-a**\
  Change only the time of the last access, unless
  **-m**
  is given as well.

- **-m**\
  Change only the time of the last change, unless
  **-a**
  is given as well.

- **-c**\
  Do not make a
  *file*
  that is not there, and say nothing about it.

- **-h**\
  Change the times of a symbolic link itself instead of its target.

- **-r** *ref_file*\
  Take the times of the
  *ref_file*.

- **-t** *time*\
  Take the
  *time*
  \[\[*CC*\]*YY*\]*MMDDhhmm*\[<b>.</b>*SS*\]:
  the century, the year, the month, the day, the hour, the minute and the
  second.
  Without the year it is this one; a year
  *YY*
  from 69 on is in the 1900s, below in the 2000s.

- **-d** *date_time*\
  Take the time
  *YYYY*<b>-</b>*MM*<b>-</b>*DD*<b>T</b>*hh*<b>:</b>*mm*<b>:</b>*SS*,
  where a space can stand for the
  **T**,
  a fraction of the second can follow after a dot or a comma, and a
  **Z**
  at the end makes it UTC.
  The seconds or the whole time of the day can be left out, and
  <b>@</b>*seconds*
  is that many seconds since 1970.

An argument of
**--**
ends the options.

## ENVIRONMENT

- **TZ**\
  The zone of the local times, which is sent to the service of time zones
  **tzd**(1).
  Without it, the zone is the one of the service.

## EXIT STATUS

- **0**\
  All files were changed or made.

- **1**\
  An option or a time was wrong, no
  *file*
  was given, or a file could not be changed or made.

## DIAGNOSTICS

A wrong option, a missing operand or more than one source of a time give the
line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place of the failed call or what was wrong, and the name, for example

```
0	errno	coreutils:invalid time	202013010000
```

## EXAMPLES

Make an empty file, or mark one as changed now:

```
touch stamp
```

Give a file the time of another one:

```
touch -r original.txt copy.txt
```

Set a time in UTC:

```
touch -d 2026-01-01T00:00:00Z release.tar
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**touch**
follows POSIX.1-2024 (Issue 8).
The zone of
**TZ**
is the one that the service of time zones tells for it, so that the local time
is UTC without the service.
Times before 1970, which the standard leaves to the implementation, are
refused.
**-h**,
<b>@</b>*seconds*
and a
*date_time*
without the time of the day or its seconds are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**touch**
9\.7:

- The times that are set and the exit status are the same, also with
  **TZ**
  set to zones like Europe/Berlin, America/New_York, Asia/Kolkata or
  **CET-1CEST,M3.5.0,M10.5.0/3**.

- GNU
  **touch**
  takes
  **-d**
  together with
  **-r**
  as a time relative to the one of the
  *ref_file*,
  takes times before 1970, many more forms of
  *date_time*
  like
  *next week*,
  and also has
  **-f**,
  **--time**,
  the long forms like
  **--no-create**,
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *touch: invalid date format '202013010000'*
  form of GNU.

## SEE ALSO

[**date**(1)](date.1.md),
[**ls**(1)](ls.1.md),
**utimensat**(2)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**touch**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/touch.html>
