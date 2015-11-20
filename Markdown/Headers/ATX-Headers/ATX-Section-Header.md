This topic details the AMDL syntax and semantics of ATX-style section headers.

# ATX-Style Section Header

## Function

An ATX-style section header serves the following purposes:

1. Specify the section's title.
1. Terminate the topic's introduction, if one is present.
1. Start a new section.
1. Optionally, assign values to the section's attributes.

## Syntax

A line consisting of:

1. optionally, up to three space characters, followed by
2. two to six `#` characters, followed by
3. one or more space characters, followed by
4. text, followed by,
5. optionally, any number of space characters followed by any number of `#` characters, followed by,
6. optionally, an attribute enclosure.

The text must be XML-escaped, i.e.

* all occurrences of `&lt;` must be replaced with `&amp;lt;`,
* all occurrences of `&gt;` must be replaced with `&amp;gt;`, and
* all occurrences of `&amp;` must be replaced with `&amp;amp;`.

## Example

```AMDL
## Example
```

## Example Output

The preceding section's header.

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
  If no attribute value is specified for a section with an ATX-style header, a section outline _should not_ be generated.
  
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

## Notes

### Differences from PM

1. Class specifications are undefined.

## amdl2maml Support

Partial, pending parser modification.
1. Outlines are suppressed for all ATX-style headers.
1. Attributes are misinterpreted as part of the header text.

## See Also

### Concepts
[](ATX-Headers)

### Other Resources
[](MAML-Introduction)
[](Setext-Section-Header)
[](ATX-Topic-Header)

[PM]: http://pandoc.org/README.html#headers "Pandoc's Markdown: Headers"
