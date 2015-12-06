This topic details the AMDL syntax and semantics of [images](@images).

Images
======

## Function

Embed an image in a document.

## Syntax

A link preceded by a `!` character, optionally followed by an attribute enclosure.

An image occurring by itself in a paragraph will be rendered as a [block image](@block-image); otherwise, it will be rendered as an [inline image](@inline-image).

The link text of a block image will be interpreted as the image's caption.
If no link text is specified, a captionless image will be generated.

:::tip
Inserting a nonbreaking space after a lone image will cause it to be rendered as an inline image.
:::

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

## Attributes

Images may be assigned attributes through _attribute enclosures_ using the following syntax:

	{#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
- Ignored.

### _`class`_
- any of the following:

  * `inline` - the image will be rendered as an _inline image_.

### `altText`
- a string value that will be used as the alternate text.
  If no value is specified, the link value will be used.

### `caption`
- a string value that will be used as the caption in a block image.
  If no value is specified, the link text will be used.

### `placement`
- one of the following:

  * `near`
  * `center`
  * `far`

  If no value is specified, `near` will be used.

### `captionPlacement`
- one of the following:

  * `before`
  * `after`

  If no value is specified, `before` will be used.

### `captionLead`
- a string value that will be used as the caption lead-in.

## Differences from PM

PM does not define image attributes.

## amdl2maml Support

Partial, pending parser modification.

### Limitations
1. Alt text is unsupported.
1. Attributes are unsupported.

### Current Workaround
Manually edit the image's properties in the SHFB project.

## See Also

[](MAML-MediaLink)
[](MAML-MediaLinkInline)
[](MAML-Media-Elements)
[](Markdown)

[Pandoc]: (http://pandoc.org/README.html#images) "Pandoc's Markdown: Images"
