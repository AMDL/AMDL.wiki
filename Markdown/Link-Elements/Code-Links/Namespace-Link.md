[Namespace links](@namespace-link) are used for referencing namespaces containing managed types.

Namespace Link
==============

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

## Examples

```AMDL
[N:Amdl.Maml.Converter]
```

```AMDL
[AMDL To MAML Converter classes and enumerations](N:Amdl.Maml.Converter)
```

## Example Output

[](N:Amdl.Maml.Converter)

[AMDL To MAML Converter classes and enumerations](N:Amdl.Maml.Converter)

## Differences from PM
1. PM does not define code link elements.

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](N:Amdl.Maml.Converter)
```

## See Also

[](Code-Links)
