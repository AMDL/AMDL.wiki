This topic details the AMDL syntax and semantics of [ordinary strong emphasis](@ordinary-strong-emphasis).

Ordinary Strong Emphasis
========================

## Function

TBD. <!-- TODO -->

## Syntax

TBD. <!-- TODO -->

## Examples

```AMDL
This is an **ordinary strong emphasis**.
```

```AMDL
This also __works__.
```

```AMDL
This ** doesn't **.
```

## Example Output

This is an **ordinary strong emphasis**.

This also __works__.

This ** doesn't **.

## Differences from PM

1. [Pandoc](http://pandoc.org/README.html#emphasis) (as well as others) refers to ordinary strong emphasis simply as _strong emphasis_.
   _Ordinary strong emphasis_ is the term used throughout this documentation for the element in order to differentiate it from the general concept of [strong emphasis](@strong-emphasis),
   which encompasses all _strong emphasis elements_, i.e.
   1. [ordinary strong emphasis](Ordinary-Strong-Emphasis) and
   1. [special stong emphasis](Special-Strong-Emphasis).


## amdl2maml Support

Complete.

## See Also

### Other Resources
[](MAML-LegacyBold)
[](Inline-Elements)

[PM]: http://pandoc.org/README.html#emphasis "Pandoc's Markdown: Emphasis"