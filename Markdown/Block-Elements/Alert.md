This topic details the AMDL syntax and semantics of [alert](@alert) elements.

Alert
=====

## Function

TBD

## Syntax

1. a line consisting of

   1. _n_&nbsp;`:` characters where _n_ ≥ 3, followed by,
   2. optionally, a _class_ attribute value;

2. _alert contents_, consisting of any number of lines, where each line

   1. does *not* start with _l_&nbsp;`:` characters where _l_ ≥ _n_;

3. a line starting with _m_&nbsp;`:` characters where _m_ ≥ _n_.

## Examples

```AMDL
:::note
This is so much better than MAML.
:::
```

```AMDL
:::caution
The _class_ attribute value is case sensitive.
:::
```

```AMDL
:::security
Do not edit MAML without proper insurance.
:::
```

```AMDL
:::J#
This could have contained J#-specific usage notes, if anybody knew what that is.
:::
```

## Example Output

:::
This is so much better than MAML.
:::

:::caution
The _class_ attribute value is case sensitive.
:::

:::security
Do not edit MAML without proper insurance.
:::

:::J#
This could have contained J#-specific usage notes, if anybody knew what that is.
:::

## Differences from PM

1. No _alert_ element exists in PM.

## amdl2maml Support

Partial.

### Limitations

1. Alerts can only contain inline elements.

## See Also

### Other Resources
[](MAML-Alert)
[](Block-Elements)

[markdown-it]: https://github.com/markdown-it/markdown-it