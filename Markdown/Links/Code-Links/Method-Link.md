[Method links](@method-link) are used for referencing member methods of managed types.

Method Link
===========

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

## Examples

```AMDL
[M:Amdl.Maml.Converter.LayoutIndexer.IndexAsync(Amdl.Maml.Converter.Paths,System.Threading.CancellationToken)]
```

```AMDL
[Indexes the content layout](M:Amdl.Maml.Converter.LayoutIndexer.IndexAsync(Amdl.Maml.Converter.Paths,System.Threading.CancellationToken))
```

## Example Output

[](M:Amdl.Maml.Converter.LayoutIndexer.IndexAsync(Amdl.Maml.Converter.Paths,System.Threading.CancellationToken))

[Indexes the content layout](M:Amdl.Maml.Converter.LayoutIndexer.IndexAsync(Amdl.Maml.Converter.Paths,System.Threading.CancellationToken))

## Attributes

An event link may be assigned attributes through an _attribute enclosure_ using the following syntax:

    {#_identifier_ ._class1_ ._class2_ _name1_="_value1_" _name2_="_value2_" ...}

The following attributes are defined:

### _`identifier`_
- Ignored.

### _`class`_
- any of the following:

  * `qualifyHint` - equivalent to specifying `true` as the value of `qualifyHint`.
  * `autoUpgrade` - equivalent to specifying `true` as the value of `autoUpgrade`.

### `qualifyHint`
- a Boolean value indicating whether the name of the defining type will be included in the link text.
  If no value is specified, the type name will be excluded.

### `autoUpgrade`
- a Boolean value indicating whether the link target will be set to the topic that list the method's overloads.
  If no value is specified or no overloads exist, the link target will be set to the specific method's topic.

## Differences from PM
1. PM does not define code link elements.

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](M:Amdl.Maml.Converter.LayoutIndexer.IndexAsync(Amdl.Maml.Converter.Paths,System.Threading.CancellationToken))
```

## See Also

[](Code-Links)
