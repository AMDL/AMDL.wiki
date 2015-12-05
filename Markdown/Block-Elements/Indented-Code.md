This topic details the AMDL syntax and semantics of [indented code](@indented-code) blocks.

Indented Code
=============

## Function

TBD

## Syntax

A block of text indented four spaces or one tab.

An indented code block consisting of a single line shall be interpreted as a [command](@command) block; otherwise, it shall be interpreted as a [non-specific code](@non-specific-code) block.

Inside a _command_ block:

1. [Command parameters](@command-parameters) may be specified using [ordinary weak emphasis](Ordinary-Weak-Emphasis).
1. [Command switches](@command-switches) may be specified using [ordinary strong emphasis](Ordinary-Strong-Emphasis).

:::note
Spaces and tabs are invisible in most editors, which might lead to unexpected results.
It is therefore more advisable to use [](Fenced-Code) for code blocks.
:::

## Examples

### 1. Command:

```AMDL
    XCOPY **/s** **/e** _sourceFileSpec_ _destFileSpec_
```

### 2. Non-specific code:

```AMDL
    10 PRINT "Hello, Cruel World!"
    20 GOTO 10
```

## Example Output

### 1. Command:

    XCOPY **/s** **/e** _sourceFileSpec_ _destFileSpec_

### 2. Non-specific code:

	10 PRINT "Hello, Cruel World!"
    20 GOTO 10

## Differences from PM

1. No _command_ element exists in PM.
1. No inline formatting is allowed in PM indented code blocks.

## amdl2maml Support

Complete.

## See Also

### Other Resources
[](MAML-Code)
[](MAML-Command)
[](MAML-System)
[](MAML-Replaceable)
[](Fenced-Code)
[](Block-Elements)

[PM]: (http://pandoc.org/README.html#indented-code-blocks) "Pandoc's Markdown: Indented Code Blocks"