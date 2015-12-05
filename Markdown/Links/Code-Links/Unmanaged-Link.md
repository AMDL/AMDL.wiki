# Unmanaged Link

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

:::
This element does not result in an actual link to the referenced item.
:::

## Example

```AMDL
[U:SetWindowPlacement]
```

## Example Output

[](U:SetWindowPlacement)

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

### Concepts
[](Code-Links)
