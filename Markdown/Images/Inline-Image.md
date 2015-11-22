# Inline Image

## Syntax

A link immediately preceded by a `!` character.

## Examples

```AMDL
This is an inline image:
![](Castle.png "Pirate Sandcastle")
```

```AMDL
![](Castle.png "Pirate Sandcastle")
is also an inline image.
```

## Example Output

This is an inline image:
![](Castle.png "Pirate Sandcastle")

![](Castle.png "Pirate Sandcastle")
is also an inline image.

## amdl2maml Support

Limited.

### Limitations
1. Alt text is discarded.

### Current Workaround
Edit the image's Properties in the SHFB project.

## See Also
### Other Resources
[](MAML-MediaLinkInline)
[](Block-Image)
[](Images)

[Pandoc]: (http://pandoc.org/README.html#images) "Pandoc's Markdown: Images"
