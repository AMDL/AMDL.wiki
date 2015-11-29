This topic details the AMDL syntax of [strikeout](@strikeout).

# Strikeout

## Syntax

N/A.

### Motivation

1. It is not standard Markdown.
2. No MAML counterpart is known to exist.
3. A trivial workaround exists, see [Workaround](#Workaround).

## amdl2maml Support

Any content enclosed in double tildes is interpreted as subscript within subscript.

## Example

```AMDL
~~Any content enclosed in double tildes is interpreted as subscript within subscript.~~
```

## Example Output

~~Any content enclosed in double tildes is interpreted as subscript within subscript.~~

## Workaround

```HTML
This element will be <s>deleted</s>
```

## See Also

### Other Resources

[Pandoc]: http://pandoc.org/README.html#strikeout "Pandoc's Markdown: Strikeout"
[](Absent-Elements)