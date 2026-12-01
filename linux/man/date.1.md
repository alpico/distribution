# DATE(1)

## NAME

date - write or set the date and the time

## SYNOPSIS

**date**
\[**-uR**\]
\[**-d** *description*\]
\[**-f** *file*\]
\[**-r** *file*\]
\[**-I**\[*form*\]\]
\[<b>--rfc-3339=</b>*form*<b>\]</b>
\[<b>+</b>*format*<b>\]</b>

**date**
\[**-u**\]
*mmddhhmm*\[\[*cc*\]*yy*\]\[<b>.</b>*ss*\]

**date**
\[**-u**\]
**-s** *description*

## DESCRIPTION

**date**
writes the time now, or the one described by
**-d**,
in the local time zone like

```
Wed Nov  4 09:25:56 CET 2026
```

or in the
*format*
behind a
**+**.
An operand of digits instead sets the clock to the month
*mm*,
the day
*dd*,
the hour
*hh*,
the minute
*mm*
and optionally the century
*cc*,
the year
*yy*
and the second
*ss*,
and writes the new time.

### Format

The
*format*
is written as it is, but for conversions:

- **%a**, **%A**, **%b**, **%B**\
  The short and the full name of the day of the week and of the month;
  **%h**
  is
  **%b**.

- **%c**, **%x**, **%X**\
  The date and the time, the date, and the time of the locale.

- **%C**, **%y**, **%Y**, **%G**, **%g**\
  The century, the year in two digits and in full, and the year of the ISO week
  in full and in two digits.

- **%m**, **%d**, **%e**, **%j**\
  The month, the day of the month with a zero or a space in front, and the day
  of the year.

- **%H**, **%I**, **%k**, **%l**, **%M**, **%S**, **%p**, **%P**\
  The hour of 24 and of 12 with a zero or with a space in front, the minute, the
  second, and
  **AM**
  or
  **PM**,
  or in lower case.

- **%u**, **%w**, **%U**, **%W**, **%V**\
  The day of the week from 1 for Monday or from 0 for Sunday, and the week of the
  year from Sunday, from Monday, or of ISO 8601.

- **%D**, **%F**, **%T**, **%R**, **%r**\
  **%m/%d/%y**,
  **%Y-%m-%d**,
  **%H:%M:%S**,
  **%H:%M**
  and
  **%I:%M:%S %p**.

- **%s**, **%N**, **%q**\
  The seconds since 1970, the nanoseconds, and the quarter of the year.

- **%z**, **%:z**, **%::z**, **%Z**\
  The offset of the zone like
  **+0100**,
  **+01:00**,
  **+01:00:00**,
  and its name.

- **%n**, **%t**, **%%**\
  A newline, a tab, and a percent sign.

Behind the
**%**
a
**-**
leaves out the padding, a
**\_**
pads with spaces, a
**0**
with zeros, a
**^**
writes capitals and a
**#**
the other case, and a number gives the width.
**E**
and
**O**
are taken and change nothing.

### Descriptions

A
*description*
is
<b>@</b>*seconds*<b>,</b>
a time since 1970, or a date like
**2026-11-04**
and a time like
**12:30:15.5**,
apart by a
**T**
or blanks, of which one may be missing.
A zone like
**Z**,
**+05:30**
or
**-0500**
may follow the time.
A time without a date is one of today, and an empty
*description*
is the start of today.

## OPTIONS

- **-u**\
  Take UTC instead of the local time zone, for writing and for setting.

- **-d** *description*\
  Write the time of the
  *description*
  instead of now.

- **-f** *file*\
  Write the time of every line of the
  *file*.

- **-r** *file*\
  Write the time of the last change of the
  *file*.

- **-s** *description*\
  Set the clock to the time of the
  *description*.

- **-I**\[\
  *form*\]
  Write the time in the form of ISO 8601, with the
  *form*
  **date**
  or without it,
  **hours**,
  **minutes**,
  **seconds**
  or
  **ns**.

- **-R**\
  Write the time in the form of RFC 5322, like
  **Wed, 04 Nov 2026 09:25:56 +0100**.

- <b>--rfc-3339=</b>*form*\
  Write the time in the form of RFC 3339 with the
  *form*
  **date**,
  **seconds**
  or
  **ns**.

- **--resolution**\
  Write the resolution of the clock.

The options have the long forms of GNU as well, like
**--date**
for
**-d**.
An argument of
**--**
ends the options.

## ENVIRONMENT

- **TZ**\
  The local time zone, like
  **Europe/Berlin**
  or
  **CET-1CEST,M3.5.0,M10.5.0/3**.
  **date**
  does not read the zone itself but sends the value to the service of time zones
  **tzd**(1),
  which tells the local times in it.
  Without
  **TZ**,
  the zone is the one of the service, from its own
  **TZ**
  or from
  */etc/localtime*.
  Without the service, or without an answer within two seconds, the time is UTC.

## EXIT STATUS

- **0**\
  The time was written, or set.

- **1**\
  An option or a description was wrong, the clock could not be set, or the output
  could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
what was wrong, and the value, for example

```
0	errno	coreutils:invalid date	x
```

## EXAMPLES

Name a file after the day:

```
tar cf backup-$(date +%F).tar data
```

Write the weekday of a date:

```
date -d 2026-12-24 +%A
```

Turn seconds since 1970 into a time in UTC:

```
date -u -d @1700000000
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**date**
follows POSIX.1-2024 (Issue 8).
All options but
**-u**
are extensions, and so are the conversions
**%k**,
**%l**,
**%N**,
**%P**,
**%q**,
**%:z**,
**%::z**
and the flags
**-**,
**\_**,
**^**
and
**#**.
Only the POSIX locale is supported, which the standard allows.
The zone of
**TZ**
is the one that
**tzd**(1)
tells for it, so that the local time is UTC without the service.

### GNU Coreutils

Compared with GNU
**date**
9\.7:

- The output and the exit status are the same for all conversions, also with
  **TZ**
  set to files like
  **Europe/Berlin**,
  **:Asia/Kolkata**
  or an absolute path, and to rules like
  **EST5EDT**,
  **CET-1CEST,M3.5.0,M10.5.0/3**
  or
  **\<+0530>-5:30**.
  Before 1970,
  **tzd**(1)
  takes no summer time of a rule, where GNU
  **date**
  does for some, like
  **NZST-12NZDT,M9.5.0,M4.1.0/3**.

- GNU
  **date**
  knows more descriptions, like
  **4 Nov 2026**,
  **11/04/2026**,
  **3pm**,
  **next friday**,
  **2 weeks ago**,
  **tomorrow**,
  names of zones and a leading
  <b>TZ="</b>*zone*<b>"</b>,
  writes the new time before it fails to set the clock,
  and also has
  **--debug**,
  **--help**
  and
  **--version**;
  **--debug**
  is taken here without an effect.

- The diagnostics have the form described above instead of the
  *date: invalid date 'x'*
  form of GNU.

## SEE ALSO

**strftime**(3),
[**touch**(1)](touch.1.md),
**tzd**(1)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**date**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/date.html>
