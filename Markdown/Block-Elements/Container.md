[Containers](@container) may be used for enclosing topic-specific content. 

Container
=========

## Syntax

1. a line consisting of

   1. _n_ `:` (_colon_) characters, where _n_ ≥ 3, followed by
   2. a _class_ attribute value;

2. _content_ consisting of any number of lines, where each line

   1. does *not* start with _l_ `:` characters where _l_ ≥ _n_;

3. a line starting with _m_ `:` characters where _m_ ≥ _n_.

If no class is specified, or if the specified class is unsupported by the specific topic type, the container will be interpreted as an [alert](Alert).

:::
The _class_ attribute is case-sensitive.
:::

## Classes

The classes listed below are supported by all topic types.
Any classes supported by a specific topic type in addition to these are listed in the corresponding [](Topic-Types) topic.

1. `relatedTopics` - equivalent to a _See Also_ section.
1. `concepts` - equivalent to a _Concepts_ sub-section in a _See Also_ section.
1. `otherResources` - equivalent to a _Other Resources_ sub-section in a _See Also_ section.
1. `reference` - equivalent to a _Reference_ sub-section in a _See Also_ section.
1. `tasks` - equivalent to a _Tasks_ sub-section in a _See Also_ section.

## Differences from PM

1. No container elements exist in PM.

## amdl2maml Support

Partial, pending parser modification.

### Limitations

1. Containers can only contain inline elements.

<!--
## Example

```AMDL
::::relatedTopics

:::concepts
[](Markdown)
:::

:::tasks
[](Howto)
:::

:::otherResources
[](Alert)
:::

::::
```

:::
Nested containers impair readability, and should therefore be avoided.
:::

## Example Output

::::relatedTopics

:::concepts
[](Markdown)
:::

:::tasks
[](HowTo)
:::

:::otherResources
[](Alert)
:::

::::
-->

[markdown-it]: https://github.com/markdown-it/markdown-it