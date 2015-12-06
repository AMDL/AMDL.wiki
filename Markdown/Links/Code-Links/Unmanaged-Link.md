[Unmanaged links](@unmanaged-link) are used for referencing unmanaged code entities.

Unmanaged Link
==============

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

:::
Unmanaged link elements are not rendered as actual links.
:::

## Example

```AMDL
[U:SetWindowPlacement]
```

## Example Output

[](U:SetWindowPlacement)

## Differences from PM
1. PM does not define code link elements.

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](U:SetWindowPlacement)
```

## See Also

### Other Resources
[](MAML-UnmanagedCodeEntityReference)

[](Code-Links)
