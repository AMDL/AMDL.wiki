# Event Link

## Syntax

TBD.

:::
The link target cannot contain spaces.
:::

## Examples

```AMDL
[E:System.ComponentModel.INotifyPropertyChanged.PropertyChanged]
```

```AMDL
[Property value changed](E:System.ComponentModel.INotifyPropertyChanged.PropertyChanged)
```

## Example Output

[](E:System.ComponentModel.INotifyPropertyChanged.PropertyChanged)

[Property value changed](E:System.ComponentModel.INotifyPropertyChanged.PropertyChanged)

## amdl2maml Support
Partial, pending parser modification.

### Limitations
* Reference-style links are unsupported.

### Current Workaround
```AMDL
[](E:System.ComponentModel.INotifyPropertyChanged.PropertyChanged)
```

## See Also

### Concepts
[](Code-Links)
