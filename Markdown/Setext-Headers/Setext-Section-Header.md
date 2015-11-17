This topic details the syntax and the AMDL semantics of the Setext-style section header.

Setext-Style Section Header
===========================

## Function

A Setext-style section header serves the following purposes:

1. Assign the section's title with the header's text.
1. Signify the termination of the topic's introduction, if present.
1. Signify the opening of a new section.
1. Indicate that a section's outline should be generated.

## Syntax

A line of text followed by a row of `-` signs.

## Example

```AMDL
Notes
-----
```

## Example Output

This topic's [Notes section](#Notes).

Notes
-----

### Implementation
A Setext-style section header indicates that a section outline _should_ be generated.
Specific implementations _may_ choose to make this function user-configurable or disable it altogether.

### Differences from PM
AMDL does not permit inline formatting in headers.

amdl2maml Support
-----------------

In progress.

## See Also
### Related Resources

[](ATX-Section-Header)
[](Setext-Topic-Header)
[](Setext-Headers)

[Pandoc]: http://pandoc.org/README.html#setext-style-headers "Pandoc's Markdown: Setext-Style Headers"
