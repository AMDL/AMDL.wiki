This topic details the AMDL syntax and semantics of [section headers](@section-headers).

Section Header
==============

## Function

Section headers serve the following purposes:

1. Specify the section's title.
1. Terminate the topic's introduction, if present.
1. Start a new section.
1. Optionally, assign values to the section's attributes.

## Syntax

Two header syntaxes are defined:

### 1. [setext-Style Section Header](@setext-section-header):

1. a line consisting of

   1. zero to three space characters, followed by
   2. text, followed by,
   3. optionally, an attribute enclosure;
   
2. a line consisting of

   1. zero to three space characters, followed by,
   2. one or more `-` characters, followed by,
   3. optionally, any number of space characters.

### 2. [ATX-Style Section Header](@atx-section-header):

1. a line consisting of

   1. optionally, up to three space characters, followed by
   2. two to six `#` characters, followed by
   3. one or more space characters, followed by
   4. text, followed by,
   5. optionally, any number of space characters followed by any number of `#` characters, followed by,
   6. optionally, an attribute enclosure.

In both syntaxes the text must be XML-escaped, i.e.

* all occurrences of `<` must be replaced with `&lt;`,
* all occurrences of `>` must be replaced with `&gt;`, and
* all occurrences of `&` must be replaced with `&amp;`.

Examples
--------

### 1. setext-style section header:

```AMDL
Examples
--------
```

### 2. ATX-style section header:

```AMDL
## Syntax
```

## Example Output

1. The [Examples](#Examples) section.
2. The [Syntax](#Syntax) section.

## Attributes

Sections may be assigned attributes through _attribute enclosures_ using the following syntax:

	{#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
  - a string value used for resolving local links to the section.
    If no value is specified, a unique identifier will be assigned based on the header text; detailed algorithm TBD.

### _`class`_
  - Ignored.

### `autoOutline`
  - a Boolean value indicating whether an automatic section outline should be generated.
    If no attribute value is specified, a section outline _should_ be generated for a section with an setex-style header,
    and _should not_ be generated for a section with an ATX-style header.
  
### `outlineDepth`
  - an integer value indicating the maximum depth of the automatic section outline, if one is generated.
    If no attribute value is specified, a zero-depth outline _should_ be generated.

### `outlineLead`
  - a string value that will be used as the lead-in text rendered before the automatic outline, if one is generated.
    If an empty string is specified, the lead-in text _should_ be omitted.
    If no attribute value is specified, a default lead-in text _may_ be used.

### `noSeeAlso`
  - a Boolean value indicating whether the _See Also_ sub-section will be excluded from the automatic section outline, if both are generated.
    If no attribute value is specified, the _See Also_ sub-section _should_ be excluded if it has an ATX-style header,
    and _shoud not_ be excluded if it has a setext-style header.

## Differences from PM

1. Class specifications are ignored.

## amdl2maml Support

Partial, pending parser modification.

### Limitations

1. Attributes are unsupported.

## See Also

### Concepts
[](Block-Elements)

### Other Resources
[](MAML-Title)
[](MAML-Introduction)
[](Topic-Header)

[PM]: http://pandoc.org/README.html#headers "Pandoc's Markdown: Headers"
