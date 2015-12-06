[Type links](@type-link) are used for referencing managed types.

Type Link
=========

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

## Examples

```AMDL
[T:Amdl.Maml.Converter.TopicConverter]
```

```AMDL
[AMDL topic converter](T:Amdl.Maml.Converter.TopicConverter)
```

## Example Output

[](T:Amdl.Maml.Converter.TopicConverter)

[AMDL topic converter](T:Amdl.Maml.Converter.TopicConverter)

## Attributes

A type link may be assigned attributes through an _attribute enclosure_ using the following syntax:

    {#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
- Ignored.

### _`class`_
- any of the following:

  * `qualifyHint` - equivalent to specifying `true` as the value of `qualifyHint`.

### `qualifyHint`
- a Boolean value indicating whether the namespace will be included in the link text.
  If no value is specified, the namespace will be excluded.

## Differences from PM
1. PM does not define code link elements.

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](T:Amdl.Maml.Converter.TopicConverter)
```

## See Also

[](Code-Links)
