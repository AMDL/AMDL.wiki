# &lt;mediaLink&gt;

## AMDL Mapping

1. The `<mediaLink>` element maps to [block image](Images#block-image).
1. The `placement` attribute of the `<image>` element maps to [placement](Images#placement).
1. The `<caption>` element text maps to [caption](Images#caption).
1. The `placement` attribute of the `<caption>` element maps to [captionPlacement](Images#captionPlacement).
1. The `lead` attribute of the `<caption>` element maps to [captionLead](Images#captionLead).

## Example

```AMDL
This is a block image:

![Sandcastle](Castle.png "Pirate Sandcastle")
```

## Notes

## amdl2maml Support

Partial, pending parser modification.

### Limitations
1. Alt text is unsupported.
1. Attributes are unsupported.

### Current Workaround
Manually edit the image properties in the SHFB project.

## See Also
### Other Resources
[](MAML-Media-Elements)