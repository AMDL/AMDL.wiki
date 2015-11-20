This topic details the AMDL syntax and semantics of Setext-style topic headers.

Setext-Style Topic Header
=========================

## Function

A Setext-style topic header serves the following purposes:

1. Specify the topic's title.
1. Terminate the topic's summary, if one is present.
1. Optionally, assign values to the topic's attributes.

## Syntax

1. A line consisting of:
   1. zero to three space characters, followed by
   2. unformatted text, followed by,
   3. optionally, an attribute enclosure, followed by

2. a line consisting of:
   1. zero to three space characters, followed by,
   2. at least three `=` character, followed by,
   3. optionally, any character sequence.

The unformatted text must be XML-escaped, i.e.

* all occurrences of `&lt;` must be replaced with `&amp;lt;`,
* all occurrences of `&gt;` must be replaced with `&amp;gt;`, and
* all occurrences of `&amp;` must be replaced with `&amp;amp;`.

If a topic's title is unspecified, the topic's identifier will be used.

## Example

```AMDL
Setext-Style Topic Header
=========================
```

## Example Output

This topic's header.

## Attributes

Topics can be assigned attributes through _attribute enclosures_ using the following syntax:

```AMDL
	{#identifier .class1 .class2 name1=value1 name2=value2 ...}
```

All attribute values containing spaces, braces (`{` and `}`), or backslashes (`\`) _must_ either

1. be enclosed in matching `'` or `"` characters, or
2. have all occurrences of these characters escaped, i.e. preceded by a `\` character.

Topic headers define the following attributes:

### `identifier`
  - a globally unique string value used for resolving internal links to the topic.
    If no value is specified, a unique identifier will be assigned based on the topic file name; detailed algorithm TBD.

### `tocOrder`
  - an integer value that will be used for determining the topic's placement in the Table of Contents.

### `tocTitle`
  - a string value that will be rendered as the link text in the link to the topic in the Table of Contents.
  If no attribute value is specified, the topic title will be used.

### `linkText`
  - a string value that will be rendered as the link text in internal links to the topic.
  If no attribute value is specified, the topic title will be used.

### `autoOutline`
  - a boolean value indicating whether an automatic topic outline should be generated.
  If no attribute value is specified for a topic with a Setext-style header, a topic outline _should_ be generated.
  
### `outlineDepth`
  - an integer value indicating the maximum depth of the automatic topic outline, if one is generated.
  If no attribute value is specified, a zero-depth outline _should_ be generated.

### `outlineLead`
  - a string value that will be used as the lead-in text rendered before the automatic outline, if one is generated.
  If an empty string is specified, the lead-in text _should_ be omitted.
  If no attribute value is specified, a default lead-in text _may_ be used.

### `excludeSeeAlso`
  - a boolean value indicating whether the top-level _See Also_ section will be excluded from the automatic topic outline, if both are generated.
  If no attribute value is specified, the top-level _See Also_ section _should not_ be excluded, i.e. it _should_ be included.

Class specifications _should_ be ignored, but _must_ be accepted as valid input.

## Notes

### Differences from PM

1. No inline formatting is permitted in topic headers.
1. Class specifications are undefined.

amdl2maml Support
-----------------

Partial, pending parser modification.
1. Topic titles are only read from the content file.
1. Outlines are generated for all Setext-style headers.
1. Attributes are misinterpreted as part of the header text.

## See Also

### Concepts
[](Setext-Headers)

### Other Resources
[](MAML-Summary)
[](ATX-Topic-Header)
[](Setext-Section-Header)

[PM]: http://pandoc.org/README.html#headers "Pandoc's Markdown: Headers"
