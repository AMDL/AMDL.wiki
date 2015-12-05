This topic details the AMDL syntax and semantics of [math](@math) elements.

Math
====

## Function

Denote a mathematical expression.

## Syntax

A math element consists of:

1. a `$` character, followed by
1. _formatted text_, followed by
1. a `$` character.

:::
The formatted text must not start with space, a digit or a `$` character, and it must not end with space.
:::

## Example

```AMDL
$Just my $0.02$.
```

## Example Output

$Just my $0.02$.

## Differences from PM

1. PM treats the contents of math elements as having TeX syntax.

## amdl2maml Support

Complete.

## See Also

### Other Resources
[](MAML-Math)
[](Inline-Elements)

[Pandoc]: http://pandoc.org/README.html#math "Pandoc's Markdown: Math"
