# Field Link

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

## Examples

```AMDL
[F:Amdl.Maml.Converter.TopicType.General]
```

```AMDL
[General topic](F:Amdl.Maml.Converter.TopicType.General)
```

## Example Output

[](F:Amdl.Maml.Converter.TopicType.General)

[General topic](F:Amdl.Maml.Converter.TopicType.General)

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](F:Amdl.Maml.Converter.TopicType.General)
```

## See Also

### Concepts
[](Code-Links)
