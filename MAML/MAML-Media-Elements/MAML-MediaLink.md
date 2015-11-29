# &lt;mediaLink&gt;

## AMDL Mapping

The `<mediaLink>` element maps to _Block Image_, see [](Image).

## Example

```AMDL
This is a block image:

![Sandcastle](Castle.png "Pirate Sandcastle")
```

## Notes

The `placement` and `lead` attributes are unmapped.

## amdl2maml Support

Limited.

### Limitations
1. Alt text is discarded.

### Current Workaround
Manually edit the image properties in the SHFB project.

## See Also
### Other Resources
[](Image)
[](MAML-Media-Elements)