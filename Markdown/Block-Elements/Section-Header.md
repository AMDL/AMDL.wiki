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
   2. one or more `-` (_hyphen_) characters, followed by,
   3. optionally, any number of space characters.

### 2. [ATX-Style Section Header](@atx-section-header):

1. a line consisting of

   1. optionally, up to three space characters, followed by
   2. two to six `#` (_hash_) characters, followed by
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

## _See Also_ Sections

If a top-level section is titled _See Also_ (case-sensitive), its contents shall be interpreted differently, i.e.

1. all elements other than links and sub-sections shall be ignored, and
1. all formatting shall be ignored.

The following sub-section titles are recognized (case-sensitive):

1. _Concepts_
1. _Other Resources_
1. _Tasks_
1. _Reference_

Links contained directly in the _See Also_ section, or in an unrecognized sub-section thereof, shall be placed in the _Other Resources_ sub-section.

External links shall be placed in the _Other Resources_ sub-section.

## Attributes

_Section attributes_ may be specified using the following syntax:

	{#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
  - a string value to be used for resolving local links to the section.
    If no value is specified, a unique identifier will be assigned based on the header text; detailed algorithm TBD.

### _`class`_
  - any of the following:
    * `autoOutline` - equivalent to specifying `autoOutline="true"`.

### `autoOutline`
  - a Boolean value indicating whether an automatic section outline should be generated.
    If no attribute value is specified, a section outline shall be generated for a section with a _setex-style header_,
    and shall not be generated for a section with an _ATX-style header_.
  
### `outlineDepth`
  - an integer value indicating the maximum depth of the automatic section outline, if one is generated.
    If no attribute value is specified, a zero-depth outline shall be generated.

### `outlineLead`
  - a string value to be used as the lead-in text rendered before the automatic outline, if one is generated.
    If an empty string is specified, the lead-in text shall be omitted.
    If no attribute value is specified, a default lead-in text shall be rendered.

## Differences from PM

N/A.

## amdl2maml Support

Partial, pending parser modification.

### Limitations:

1. Attributes are unsupported.

### Current Workarounds:

1. Use different header syntaxes to affect automatic outline rendering.

## See Also

### Other Resources
[](MAML-Title)
[](MAML-Introduction)
[](Topic-Header)
[](Block-Elements)

[PM]: http://pandoc.org/README.html#headers "Pandoc's Markdown: Headers"
