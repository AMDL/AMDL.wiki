This topic details the syntax and the AMDL semantics of the Setext-style topic header.

Setext-Style Topic Header
=========================

Function
--------

A Setext-style topic header serves the following purposes:

1. Assign the topic's title with the header's text.
1. Signify the termination of the topic's summary, if present.
1. Indicate that a topic's outline should be generated.

Syntax
------

A line of text followed by a row of `=` signs.

Example
-------

```AMDL
Setext-Style Topic Header
=========================
```

Example Output
--------------

This topic's header.

Notes
-----

### Implementation
A Setext-style topic header indicates that a topic outline _should_ be generated.
Specific implementations _may_ choose to make this function user-configurable or disable it altogether.

### Differences from PM
AMDL does not permit inline formatting in headers.

amdl2maml Support
-----------------

Completed, save for topic title assignment.

## See Also
### Related Resources

[](ATX-Topic-Header)
[](Setext-Section-Header)
[](Setext-Headers)

[Pandoc]: http://pandoc.org/README.html#setext-style-headers "Pandoc's Markdown: Setext-Style Headers"
