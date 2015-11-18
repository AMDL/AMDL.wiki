This topic details the syntax and the AMDL semantics of the ATX-style topic header.

# ATX-Style Topic Header

## Function

An ATX-style topic header serves the following purposes:

1. Assign the topic's title with the header's text.
1. Signify the termination of the topic's summary, if present.
1. Indicate whether a topic's outline should be generated.
1. Optionally indicate the topic outline level.

## Syntax

A `#` sign and a line of text, optionally followed by a `#` sign.

## Example

```AMDL
# ATX-Style Topic Header
```

## Example Output

This topic's header.

## Notes

### Differences from PM
AMDL does not permit inline formatting in headers.

## amdl2maml Support

Completed, save for outline indication and topic title assignment.

## See Also
### Other Resources

[](MAML-Summary)
[](Setext-Topic-Header)
[](ATX-Section-Header)
[](ATX-Headers)

[Pandoc]: http://pandoc.org/README.html#atx-style-headers "Pandoc's Markdown: ATX-Style Headers"
