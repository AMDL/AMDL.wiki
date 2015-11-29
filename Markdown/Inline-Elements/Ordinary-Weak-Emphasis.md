This topic details the AMDL syntax and semantics of [ordinary weak emphasis](@ordinary-weak-emphasis).

Ordinary Weak Emphasis
======================

## Function

TBD. <!-- TODO -->

## Syntax

TBD. <!-- TODO -->

## Examples

```AMDL
This is an *ordinary weak emphasis*.
```

```AMDL
This also _works_.
```

```AMDL
This * doesn't *.
```

## Example Output

This is an *ordinary weak emphasis*.

This also _works_.

This * doesn't *.

## Differences from PM

1. [Pandoc](http://pandoc.org/README.html#emphasis) (as well as others) refers to ordinary weak emphasis simply as _emphasis_.
   _Ordinary weak emphasis_ is the term used throughout this documentation for the element in order to differentiate it from the general concept of [emphasis](@emphasis),
   which encompasses all _emphasis elements_, i.e.
   1. [ordinary weak emphasis](Ordinary-Weak-Emphasis),
   1. [ordinary strong emphasis](Ordinary-Strong-Emphasis),
   1. [special weak emphasis](Special-Weak-Emphasis) and
   1. [special stong emphasis](Special-Strong-Emphasis).

## amdl2maml Support

Complete.

## See Also

### Other Resources
[](MAML-LegacyItalic)
[](Inline-Elements)

[PM]: http://pandoc.org/README.html#emphasis "Pandoc's Markdown: Emphasis"