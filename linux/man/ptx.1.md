# PTX(1)

## NAME

ptx - write a permuted index

## SYNOPSIS

**ptx**
\[**-AfORr**\]
\[**-F** *flag*\]
\[**-g** *gap*\]
\[**-i** *file*\]
\[**-M** *macro*\]
\[**-o** *file*\]
\[**-w** *width*\]
\[*file* ...\]

## DESCRIPTION

**ptx**
writes every word of the
*file*s,
or of the standard input, with its context around it, sorted by the word, here in a width of 56:

```
$ ptx -w 56 fox.txt
   lazy dog.       The quick   brown fox jumps over the
     fox jumps over the lazy   dog.         The quick brown
```

The input is cut into contexts at the end of a sentence: a period, question
or exclamation mark, maybe followed by closing parentheses or quotes, in
front of the end of a line, a tab or two spaces.
A word is a run of letters.
The words are sorted by their bytes.

A line has the context in front of the word in its left half, aligned to the
right, and the word with the context behind it in its right half, apart by a
gap, in a width of 72.
Where a context does not fit, a
**/**
marks the cut.
What does not fit behind the word goes into the left half if it has room,
and what does not fit in front of it into the right half.

## OPTIONS

- **-A**\
  Take the name of the file and the number of the line as the reference of a
  context, which is written in front of the line with a colon behind it.

- **-r**\
  Take the first word of an input line as the reference of the rest of the
  line, which is also the end of the context.

- **-R**\
  Write the reference behind the line, after the width and the gap, so that
  the width does not count it.

- **-f**\
  Sort without case.

- **-i** *file*\
  Leave out the words of the
  *file*,
  one in a line.

- **-o** *file*\
  Only take the words of the
  *file*.

- **-w** *width*\
  The width of a line instead of 72.

- **-g** *gap*\
  The gap between the halves instead of 3 columns.

- **-F** *flag*\
  Mark the cuts with the
  *flag*
  instead of
  **/**.

- **-O**\
  Write every line as a call of the roff macro
  **.xx**
  with the fields as arguments: the context behind that moved left, the one in
  front, the word with the one behind, the one in front that moved right, and
  the reference, with quotes doubled.

- **-M** *macro*\
  The name of the macro of
  **-O**
  instead of
  **xx**.

An argument of
**--**
ends the options.

## EXIT STATUS

- **0**\
  The index was written.

- **1**\
  An option or a number was wrong, a file could not be read, or the output
  could not be written.

## DIAGNOSTICS

A wrong option gives the line
*invalid argument*
and the usage.
Other errors are written as one line of tab-separated fields: the error
number, the word
**errno**,
the place or what was wrong, and the name, for example

```
2	errno	coreutils:open()	missing
```

## EXAMPLES

An index of a text with the lines of the words:

```
ptx -A -i stopwords chapter.txt
```

An index for groff:

```
ptx -O -M idx -r index.txt > index.ms
```

## COMPATIBILITY

### POSIX.1-2024

POSIX.1-2024 has no
**ptx**
utility.

### GNU Coreutils

Compared with GNU
**ptx**
9\.7:

- The contexts, the order and the fields are the same, but for the context in
  front of the word that moves into the right half: GNU
  **ptx**
  puts less of it there, so that lines of longer contexts differ.

- GNU
  **ptx**
  also has
  **-G**
  for the form of System V,
  **-S**
  and
  **-W**
  for the regular expressions of sentences and words,
  **-b**
  for the characters that break words,
  **-T**
  for TeX,
  **-t**,
  the long options,
  **--help**
  and
  **--version**,
  and it takes options after the files.

- The diagnostics have the form described above instead of the
  *ptx: missing: No such file or directory*
  form of GNU.

## SEE ALSO

[**sort**(1)](sort.1.md)
