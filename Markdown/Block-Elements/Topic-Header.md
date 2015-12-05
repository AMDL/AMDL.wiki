This topic details the AMDL syntax and semantics of [topic headers](@topic-headers).

Topic Header
============

## Function

Topic headers serve the following purposes:

1. Specify the topic's title.
1. Terminate the topic's summary, if present.
1. Optionally, assign values to the topic's attributes.

## Syntax

Two header syntaxes are defined:

### 1. [setext-Style Topic Header](@setext-topic-header):

1. a line consisting of

   1. zero to three space characters, followed by
   2. unformatted text, followed by,
   3. optionally, an attribute enclosure;
   
2. a line consisting of

   1. zero to three space characters, followed by,
   2. one or more `=` characters, followed by,
   3. optionally, any number of space characters.

### 2. [ATX-Style Topic Header](@atx-topic-header):

1. a line consisting of

   1. optionally, up to three space characters, followed by
   2. a `#` character, followed by
   3. one or more space characters, followed by
   4. unformatted text, followed by,
   5. optionally, any number of space characters followed by any number of `#` characters, followed by,
   6. optionally, an attribute enclosure.

In both syntaxes the text must be XML-escaped, i.e.

* all occurrences of `<` must be replaced with `&lt;`,
* all occurrences of `>` must be replaced with `&gt;`, and
* all occurrences of `&` must be replaced with `&amp;`.

If a topic's title is unspecified, the topic's identifier will be used.

## Examples

### 1. setext-style topic header:

```AMDL
Topic Header
============
```

### 2. ATX-style topic header:

```AMDL
# Headers
```

## Example Output

1. This topic's header.
2. The header of the [](Block-Elements) topic.

## Attributes

Topics may be assigned attributes through _attribute enclosures_ using the following syntax:

	{#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
  - a globally unique string value used for resolving internal links to the topic.
    If no value is specified, a unique identifier will be assigned based on the topic file name; detailed algorithm TBD.

### _`class`_
  - Ignored.

### `autoOutline`
  - a Boolean value indicating whether an automatic topic outline should be generated.
    If no attribute value is specified, a topic outline _should_ be generated for a topic with a setext-style header,
	and _should not_ be generated for a section with an ATX-style header.
  
### `outlineDepth`
  - an integer value indicating the maximum depth of the automatic topic outline, if one is generated.
    If no attribute value is specified, a zero-depth outline _should_ be generated.

### `outlineLead`
  - a string value that will be used as the lead-in text rendered before the automatic outline, if one is generated.
    If an empty string is specified, the lead-in text _should_ be omitted.
    If no attribute value is specified, a default lead-in text _may_ be used.

### `noSeeAlso`
  - a Boolean value indicating whether the top-level _See Also_ section will be excluded from the automatic topic outline, if both are generated.
    If no attribute value is specified, the top-level _See Also_ section _should_ be excluded if it has an ATX-style header,
    and _shoud not_ be excluded if it has a setext-style header.

## Differences from PM

1. No inline formatting is permitted in topic headers.
1. Class specifications are ignored.

## amdl2maml Support

Partial, pending parser modification.

### Limitations

1. Topic titles are only read from the content file.
1. Attributes are unsupported.

## See Also

### Concepts
[](Topic-Metadata)
[](Block-Elements)

### Other Resources
[](MAML-Summary)
[](Section-Header)

[PM]: http://pandoc.org/README.html#headers "Pandoc's Markdown: Headers"
