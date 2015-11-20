This topic details the AMDL syntax and semantics of Setext-style section headers.

# Setext-Style Section Header

## Function

A Setext-style section header serves the following purposes:

1. Specify the section's title.
1. Terminate the topic's introduction, if present.
1. Start a new section.
1. Optionally, assign values to the section's attributes.

## Syntax

1. A line consisting of:
   1. zero to three space characters, followed by
   2. text, followed by,
   3. optionally, an attribute enclosure, followed by

2. a line consisting of:
   1. zero to three space characters, followed by,
   2. at least three `-` character, followed by,
   3. optionally, any character sequence.

The text must be XML-escaped, i.e.

* all occurrences of `&lt;` must be replaced with `&amp;lt;`,
* all occurrences of `&gt;` must be replaced with `&amp;gt;`, and
* all occurrences of `&amp;` must be replaced with `&amp;amp;`.

## Example

```AMDL
Notes
-----
```

## Example Output

The [Notes](#Notes) section.

## Attributes

Sections can be assigned attributes through _attribute enclosures_ using the following syntax:

```AMDL
	{#identifier .class1 .class2 name1=value1 name2=value2 ...}
```

All attribute values containing spaces, braces (`{` and `}`), or backslashes (`\`) _must_ either

1. be enclosed in matching `'` or `"` characters, or
2. have all occurrences of these characters escaped, i.e. preceded by a `\` character.

Section headers define the following attributes:

### `identifier`
  - a string value used for resolving internal links to the section.
    If no value is specified, a unique identifier will be assigned based on the header text; detailed algorithm TBD.

### `autoOutline`
  - a boolean value indicating whether an automatic section outline should be generated.
  If no attribute value is specified for a section with an Setex-style header, a section outline _should_ be generated.
  
### `outlineDepth`
  - an integer value indicating the maximum depth of the automatic section outline, if one is generated.
  If no attribute value is specified, a zero-depth outline _should_ be generated.

### `outlineLead`
  - a string value that will be used as the lead-in text rendered before the automatic outline, if one is generated.
  If an empty string is specified, the lead-in text _should_ be omitted.
  If no attribute value is specified, a default lead-in text _may_ be used.

### `excludeSeeAlso`
  - a boolean value indicating whether the _See Also_ sub-section will be excluded from the automatic section outline, if both are generated.
  If no attribute value is specified, the _See Also_ sub-section _should not_ be excluded, i.e. it _should_ be included.

Class specifications _should_ be ignored, but _must_ be accepted as valid input.

Notes
-----

### Differences from PM

1. Class specifications are undefined.

amdl2maml Support
-----------------

Partial, pending parser modification.
1. Outlines are generated for all Setext-style headers.
1. Attributes are misinterpreted as part of the header text.

## See Also

### Concepts
[](Setext-Headers)

### Other Resources
[](MAML-Introduction)
[](ATX-Section-Header)
[](Setext-Topic-Header)

[PM]: http://pandoc.org/README.html#headers "Pandoc's Markdown: Headers"
