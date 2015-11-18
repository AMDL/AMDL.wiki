This topic details the syntax and the AMDL semantics of the ATX-style section header.

# ATX-Style Section Header

## Function

An ATX-style section header serves the following purposes:

1. Assign the section's title with the header's text.
1. Signify the termination of the topic's introduction, if present.
1. Signify the opening of a new section.
1. Indicate whether a section's outline should be generated.
1. Optionally indicate the section outline level.

## Syntax

Two to six `#` signs and a line of text, optionally followed by any number of `#` signs.

## Example

```AMDL
## Example
```

## Example Output

The preceding section's header.

## Notes

### Differences from PM
AMDL does not permit inline formatting in headers.

## amdl2maml Support

Completed, save for outline indication.

## See Also
### Other Resources

[](MAML-Introduction)
[](Setext-Section-Header)
[](ATX-Topic-Header)
[](ATX-Headers)

[Pandoc]: http://pandoc.org/README.html#atx-style-headers "Pandoc's Markdown: ATX-Style Headers"
