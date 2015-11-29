This topic details the AMDL syntax and semantics of [images](@images).

Image
=====

## Function

Embed an image in a document.

## Syntax

A link immediately preceded by a `!` character; formalized syntax TBD.

An image appearing as the sole entity in its block _should_ be interpreted as a [block image](@block-image); otherwise, it _should_ be interpreted as an [inline image](@inline-image).

The link text of a block image _should_ be interpreted as the image's caption.
If no link text is specified, a captionless image _should_ be generated.

## Examples

### 1. Inline image 1:

```AMDL
This is an inline image:
![](Castle.png "Pirate Sandcastle")
```

### 2. Inline image 2:

```AMDL
![](Castle.png "Pirate Sandcastle")
is also an inline image.
```

### 3. Block image:

```AMDL
This is a block image:

![Sandcastle](Castle.png "Pirate Sandcastle")
```

## Example Output

### 1. Inline image 1:

This is an inline image:
![](Castle.png "Pirate Sandcastle")

### 2. Inline image 2:

![](Castle.png "Pirate Sandcastle")
is also an inline image.

### 3. Block image:

This is a block image:

![Sandcastle](Castle.png "Pirate Sandcastle")

## amdl2maml Support

Limited.

### Limitations
1. Alt text is discarded.

### Current Workaround
Manually edit the image's properties in the SHFB project.

## See Also

### Concepts
[](Markdown)

### Other Resources
[](MAML-MediaLink)
[](MAML-MediaLinkInline)

[Pandoc]: (http://pandoc.org/README.html#images) "Pandoc's Markdown: Images"
