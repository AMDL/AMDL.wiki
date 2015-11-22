This topic details the AMDL syntax and semantics of definition lists.

Definition List
===============

## Function

Definition lists are used for listing terms along with their definitions.

## Syntax

A definition list consists of a sequence of _definition list items_.
A _definition list item_ consists of

   1. a line of text, followed by

   2. one or more _definitions_. A _definition_ consists of

      1. optionally, a blank line, followed by,
      2. optionally, up to three space characters, followed by
      3. a colon, followed by
      4. four space characters or one tab stop, followed by
      5. any inline elements.

Lazy continuation TBD.

## Example

```AMDL
Term
:	Definition
```

## Example Output

<dl><dt>Term</dt><dd>Definition</dd></dl>

## Differences from PM

N/A.

## amdl2maml Support

Absent, pending parser modification.

### Current Workaround:

```AMDL
### Term
- Definition
```

## See Also

### Other Resources
[](MAML-DefinitionTable)
[](Block-Elements)

[PM]: http://pandoc.org/README.html#definition-lists "Pandoc's Markdown: Definition Lists"