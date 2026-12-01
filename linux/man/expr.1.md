# EXPR(1)

## NAME

expr - evaluate an expression

## SYNOPSIS

**expr**
*operand*
...

## DESCRIPTION

**expr**
evaluates the expression that its operands make, each operator and each value
one operand, and writes the result and a newline.
A first operand of
**--**
is dropped.

The operators, from the lowest precedence on, are all left associative:

- *a* **|** *b*\
  *a*
  if it is neither empty nor zero, otherwise
  *b*
  if it is not empty, otherwise 0.

- *a* **&** *b*\
  *a*
  if neither is empty or zero, otherwise 0.

- *a* **=** *b*<b>,</b> *a* **!=** *b*<b>,</b> *a* **\<** *b*<b>,</b> *a* **\<=** *b*<b>,</b> *a* **>** *b*<b>,</b> *a* **>=** *b*\
  1 if the comparison is true, otherwise 0.
  Two integers are compared as numbers, other values by their bytes.
  **==**
  is the same as
  **=**.

- *a* **+** *b*<b>,</b> *a* **-** *b*\
  The sum and the difference of two integers.

- *a* **\*** *b*<b>,</b> *a* **/** *b*<b>,</b> *a* **%** *b*\
  The product, the quotient rounded towards zero, and the remainder of two
  integers.

- *string* **:** *pattern*\
  Match the basic regular expression
  *pattern*
  at the start of the
  *string*.
  With a group
  **\\(...\\)**
  the result is the part that the first group matched, or the empty string;
  otherwise it is the number of the bytes that matched, 0 without a match.

Parentheses
**(**
and
**)**
group.
An integer is an operand of digits with an optional minus in front; integers
can have any number of digits.

The words
**match**,
**substr**,
**index**
and
**length**
are functions:
**match** *string pattern*
is the same as
**:**,
**substr** *string pos len*
the part of
*len*
bytes from the place
*pos*
on, counted from 1,
**index** *string chars*
the place of the first byte of
*chars*
in the
*string*,
and
**length** *string*
its length.
**+** *token*
takes the
*token*
as a string, also when it is an operator or a function.

The
*pattern*
is a basic regular expression of POSIX; a backslash in front of a character
that has no meaning with it stands for that character.

## EXIT STATUS

- **0**\
  The result is neither empty nor zero.

- **1**\
  The result is empty or zero.

- **2**\
  The expression is wrong, like a division by zero or an operator without its
  values.

- **3**\
  Another error, like an output that could not be written.

## DIAGNOSTICS

Errors are written as one line of tab-separated fields: the error number, the
word
**errno**,
what was wrong, and the operand it is about, for example

```
0	errno	coreutils:syntax error: missing argument after	+
```

## EXAMPLES

Count in a loop of the shell:

```
i=$(expr "$i" + 1)
```

Take the name of a file without its extension:

```
expr "$file" : '\(.*\)\.[^.]*$'
```

Check that a value is a number:

```
expr "$n" : '[0-9]*$' > /dev/null
```

## COMPATIBILITY

### POSIX.1-2024

This version of
**expr**
follows POSIX.1-2024 (Issue 8).
The integers have no size limit, and
**^**
at the start of a
*pattern*
is an anchor, which the standard leaves open.
The functions,
**==**
and
**+**
are extensions.
Only the POSIX locale is supported, which the standard allows.

### GNU Coreutils

Compared with GNU
**expr**
9\.7:

- The results and the exit statuses are the same for the expressions of POSIX.

- GNU
  **expr**
  also takes the extensions of GNU in a
  *pattern*,
  like
  **\\+**,
  **\\|**
  and
  **\\w**,
  and compares strings by the collation of the locale.

- GNU
  **expr**
  also has
  **--help**
  and
  **--version**.

- The diagnostics have the form described above instead of the
  *expr: division by zero*
  form of GNU.

## SEE ALSO

**sh**(1),
[**test**(1)](test.1.md),
**regex**(7)

The Open Group Base Specifications Issue 8, IEEE Std 1003.1-2024, the
**expr**
utility:\
<https://pubs.opengroup.org/onlinepubs/9799919799/utilities/expr.html>
