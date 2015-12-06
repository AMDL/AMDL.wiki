[Field links](@field-link) are used for referencing member fields of managed types.

Field Link
==========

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

## Attributes

A field link may be assigned attributes through an _attribute enclosure_ using the following syntax:

    {#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
- Ignored.

### _`class`_
- any of the following:

  * `qualifyHint` - equivalent to specifying `true` as the value of `qualifyHint`.

### `qualifyHint`
- a Boolean value indicating whether the name of the defining type will be included in the link text.
  If no value is specified, the type name will be excluded.

## Differences from PM
1. PM does not define code link elements.

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](F:Amdl.Maml.Converter.TopicType.General)
```

## See Also

[](Code-Links)
