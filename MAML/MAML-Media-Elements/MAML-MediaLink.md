# &lt;mediaLink&gt;

## AMDL Mapping

1. The `<mediaLink>` element directly maps to [](Block-Image).
1. The `placement` attribute of the `<image>` element maps to [`placement`](Block-Image#placement).
1. The `<caption>` element text maps to [`caption`](Block-Image#caption).
1. The `placement` attribute of the `<caption>` element maps to [`captionPlacement`](Block-Image#captionPlacement).
1. The `lead` attribute of the `<caption>` element maps to [`captionLead`](Block-Image#captionLead).

## Example

```AMDL
This is a block image:

![Sandcastle](Castle.png "Pirate Sandcastle")
```

## Notes

## amdl2maml Support

Partial, pending parser modification.

### Limitations:
1. Alt text is unsupported.
1. Attributes are unsupported.

### Current Workarounds:
1. Manually edit the image properties in the SHFB project.
1. N/A.

## See Also
### Other Resources
[](MAML-Media-Elements)